pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'my-docker-app:v1'
        DOCKER_SERVER = '13.239.120.247'
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh '''
                    set -e
                    docker build -t "${DOCKER_IMAGE}" .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'docker-server-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    sh '''
                        set -e
                        docker save "${DOCKER_IMAGE}" | ssh -i "${SSH_KEY}" -o StrictHostKeyChecking=no "${SSH_USER}@${DOCKER_SERVER}" \
                          "docker load && (docker rm -f my-docker-app || true) && docker run -d --name my-docker-app --restart unless-stopped -p 80:80 ${DOCKER_IMAGE}"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Ali-Pipeline succeeded: built ${DOCKER_IMAGE} and deployed to ${DOCKER_SERVER}."
        }
        failure {
            echo "Ali-Pipeline failed. Check the stage logs above."
        }
    }
}
