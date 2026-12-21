// CI/CD pipeline for the Python Online Voting App ("Pipeline script from SCM")
// GitHub -> lint + tests -> Docker build -> DockerHub push -> deploy on EC2 -> smoke test
//
// Works for ANYONE who forks/clones this repo - nothing to edit in this file.
// Just click "Build Now" (first run) or "Build with Parameters" (later runs).
//
// Jenkins setup needed (one time, per Jenkins server):
//   * Docker installed on the Jenkins server, jenkins user in the docker group
//       sudo usermod -aG docker jenkins && sudo systemctl restart jenkins
//   * Credential ID 'dockerhub-creds' (Kind: Username with password)
//       Username = YOUR DockerHub username, Password = a DockerHub access token
//       -> the image is pushed to <that-username>/voting-app automatically
//   * Credential ID 'ec2-ssh-key' (SSH Username with private key) - only for remote-ec2 deploys
//   * EC2 security group: allow inbound TCP on APP_PORT (default 5000) to open the app in a browser
pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 20, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    parameters {
        string(name: 'DOCKERHUB_REPO', defaultValue: '',
               description: 'Optional. Leave EMPTY to use <your dockerhub-creds username>/voting-app')
        choice(name: 'DEPLOY_TARGET', choices: ['jenkins-server', 'remote-ec2'],
               description: 'jenkins-server = this EC2; remote-ec2 = another EC2 over SSH')
        string(name: 'EC2_HOST', defaultValue: '',
               description: 'user@ip of the remote EC2, e.g. ubuntu@1.2.3.4 (only for remote-ec2)')
        string(name: 'APP_PORT', defaultValue: '5000', description: 'Port the app is published on')
    }

    environment {
        APP_NAME  = 'voting-app'
        IMAGE_TAG = "1.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout Info') {
            steps {
                echo 'Code checked out from GitHub (SCM)'
                sh 'git log -1 --pretty=format:"Commit: %h | Author: %an | Message: %s"'
                sh 'docker --version || { echo "Docker is not installed or the jenkins user cannot use it (add jenkins to the docker group)"; exit 1; }'
                script {
                    // Fallbacks make the very first "Build Now" work, before Jenkins has registered the parameters
                    env.TARGET = (params.DEPLOY_TARGET ?: 'jenkins-server').trim()
                    env.PORT   = (params.APP_PORT ?: '5000').trim()
                    env.REMOTE = (params.EC2_HOST ?: '').trim()

                    def repo = (params.DOCKERHUB_REPO ?: '').trim()
                    if (!repo || repo.startsWith('your-dockerhub-user')) {
                        try {
                            withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                              usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                                repo = "${env.DH_USER.trim().toLowerCase()}/${env.APP_NAME}"
                            }
                        } catch (err) {
                            error "Jenkins credential 'dockerhub-creds' not found. Create it: Manage Jenkins > Credentials > " +
                                  "Username with password, ID = dockerhub-creds (DockerHub username + access token)."
                        }
                    }
                    env.IMAGE_REPO = repo.toLowerCase()

                    if (env.TARGET == 'remote-ec2' && !env.REMOTE.contains('@')) {
                        error 'DEPLOY_TARGET is remote-ec2, so set EC2_HOST to user@ip (e.g. ubuntu@1.2.3.4)'
                    }

                    echo "Image  : ${env.IMAGE_REPO}:${env.IMAGE_TAG}"
                    echo "Target : ${env.TARGET}  |  Port: ${env.PORT}"
                }
            }
        }

        stage('Lint & Unit Tests') {
            steps {
                // Tests run inside a throwaway Python container, so the Jenkins server needs no Python setup
                sh '''
                    docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp \
                        -v "$WORKSPACE":/src -w /src python:3.12-slim sh -c "
                            pip install --quiet --no-warn-script-location -r requirements-dev.txt &&
                            python -m flake8 app tests wsgi.py &&
                            python -m pytest -v --junitxml=test-results.xml --cov=app --cov-report=term
                        "
                '''
            }
            post {
                always { junit allowEmptyResults: true, testResults: 'test-results.xml' }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build --build-arg APP_VERSION="$IMAGE_TAG" \
                        -t "$IMAGE_REPO:$IMAGE_TAG" -t "$IMAGE_REPO:latest" .
                    docker images "$IMAGE_REPO"
                '''
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push "$IMAGE_REPO:$IMAGE_TAG"
                        docker push "$IMAGE_REPO:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on EC2 (Jenkins server)') {
            when { expression { env.TARGET == 'jenkins-server' } }
            steps {
                sh '''
                    SECRET_KEY=$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \\n')
                    docker rm -f "$APP_NAME" 2>/dev/null || true
                    docker run -d --name "$APP_NAME" --restart unless-stopped \
                        -p "$PORT":5000 \
                        -v voting-data:/app/data \
                        -e SECRET_KEY="$SECRET_KEY" \
                        "$IMAGE_REPO:$IMAGE_TAG"
                    docker ps --filter "name=$APP_NAME"
                '''
            }
        }

        stage('Deploy on EC2 (remote over SSH)') {
            when { expression { env.TARGET == 'remote-ec2' } }
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        SECRET_KEY=$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \\n')
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no "$REMOTE" "
                            docker pull $IMAGE_REPO:$IMAGE_TAG &&
                            (docker rm -f $APP_NAME 2>/dev/null || true) &&
                            docker run -d --name $APP_NAME --restart unless-stopped \
                                -p $PORT:5000 -v voting-data:/app/data \
                                -e SECRET_KEY=$SECRET_KEY \
                                $IMAGE_REPO:$IMAGE_TAG &&
                            docker ps --filter name=$APP_NAME
                        "
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    env.APP_HOST = env.TARGET == 'remote-ec2' ? env.REMOTE.tokenize('@').last() : 'localhost'
                }
                sh '''
                    for i in 1 2 3 4 5 6 7 8 9 10; do
                        if curl -fs "http://$APP_HOST:$PORT/health"; then
                            echo ""
                            echo "Deployment healthy"
                            exit 0
                        fi
                        echo "Waiting for app... ($i)"
                        sleep 3
                    done
                    echo "Smoke test failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${env.IMAGE_REPO}:${env.IMAGE_TAG} is live on port ${env.PORT}"
            echo "Open http://<ec2-public-ip>:${env.PORT}"
        }
        failure { echo 'FAILED: check the red stage in Stage View' }
        always  { sh 'docker image prune -f || true' }
    }
}
