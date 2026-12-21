// CI/CD pipeline for the Python Online Voting App ("Pipeline script from SCM")
// GitHub -> lint + tests -> Docker build -> DockerHub push -> deploy on EC2 -> smoke test
//
// Jenkins setup needed (see README):
//   * Docker installed on the Jenkins server, jenkins user in the docker group
//   * Credential 'dockerhub-creds'  (Username with password: DockerHub user + access token)
//   * Credential 'ec2-ssh-key'      (SSH Username with private key) - only for remote-ec2 deploys
pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 20, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    parameters {
        string(name: 'DOCKERHUB_REPO', defaultValue: 'your-dockerhub-user/voting-app',
               description: 'DockerHub repository (username/image)')
        choice(name: 'DEPLOY_TARGET', choices: ['jenkins-server', 'remote-ec2'],
               description: 'jenkins-server = this EC2; remote-ec2 = another EC2 over SSH')
        string(name: 'EC2_HOST', defaultValue: 'ubuntu@1.2.3.4',
               description: 'user@ip of the remote EC2 (only for remote-ec2)')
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
                sh 'docker --version'
                script {
                    if (params.DOCKERHUB_REPO.startsWith('your-dockerhub-user')) {
                        error 'Set DOCKERHUB_REPO to your own DockerHub repository (Build with Parameters)'
                    }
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
                        -t "$DOCKERHUB_REPO:$IMAGE_TAG" -t "$DOCKERHUB_REPO:latest" .
                    docker images "$DOCKERHUB_REPO"
                '''
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push "$DOCKERHUB_REPO:$IMAGE_TAG"
                        docker push "$DOCKERHUB_REPO:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on EC2 (Jenkins server)') {
            when { expression { params.DEPLOY_TARGET == 'jenkins-server' } }
            steps {
                sh '''
                    SECRET_KEY=$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \\n')
                    docker rm -f "$APP_NAME" 2>/dev/null || true
                    docker run -d --name "$APP_NAME" --restart unless-stopped \
                        -p "$APP_PORT":5000 \
                        -v voting-data:/app/data \
                        -e SECRET_KEY="$SECRET_KEY" \
                        "$DOCKERHUB_REPO:$IMAGE_TAG"
                    docker ps --filter "name=$APP_NAME"
                '''
            }
        }

        stage('Deploy on EC2 (remote over SSH)') {
            when { expression { params.DEPLOY_TARGET == 'remote-ec2' } }
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        SECRET_KEY=$(head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \\n')
                        ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no "$EC2_HOST" "
                            docker pull $DOCKERHUB_REPO:$IMAGE_TAG &&
                            (docker rm -f $APP_NAME 2>/dev/null || true) &&
                            docker run -d --name $APP_NAME --restart unless-stopped \
                                -p $APP_PORT:5000 -v voting-data:/app/data \
                                -e SECRET_KEY=$SECRET_KEY \
                                $DOCKERHUB_REPO:$IMAGE_TAG &&
                            docker ps --filter name=$APP_NAME
                        "
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    env.APP_HOST = params.DEPLOY_TARGET == 'remote-ec2' ? params.EC2_HOST.tokenize('@').last() : 'localhost'
                }
                sh '''
                    for i in 1 2 3 4 5 6 7 8 9 10; do
                        if curl -fs "http://$APP_HOST:$APP_PORT/health"; then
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
            echo "SUCCESS: ${params.DOCKERHUB_REPO}:${IMAGE_TAG} is live on port ${params.APP_PORT}"
            echo "Open http://<ec2-public-ip>:${params.APP_PORT}"
        }
        failure { echo 'FAILED: check the red stage in Stage View' }
        always  { sh 'docker image prune -f || true' }
    }
}
