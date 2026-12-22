pipeline {
    agent any

    environment {
        SONAR_HOST_URL = 'http://3.104.78.189:9000'
        SONAR_PROJECT_KEY = 'my-docker-app'
        DOCKER_IMAGE = 'my-docker-app:v1'
        DOCKER_SERVER = '13.239.120.247'
        DOCKER_USER = 'ubuntu'
    }

    stages {
        stage('SonarQube Scan') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        set -e
                        docker run --rm --network host \
                          -e SONAR_HOST_URL="${SONAR_HOST_URL}" \
                          -e SONAR_TOKEN="${SONAR_TOKEN}" \
                          -e SONAR_SCANNER_OPTS="-Xmx256m" \
                          -v "${WORKSPACE}:/usr/src" \
                          sonarsource/sonar-scanner-cli \
                          -Dsonar.projectKey="${SONAR_PROJECT_KEY}" \
                          -Dsonar.sources=. \
                          -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/*.css,**/*.scss,**/*.html" \
                          -Dsonar.lang.patterns.js= \
                          -Dsonar.lang.patterns.ts= \
                          -Dsonar.lang.patterns.css=
                    '''
                }
            }
        }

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
            echo "Ali-Pipeline succeeded: scanned, built ${DOCKER_IMAGE}, and deployed to ${DOCKER_SERVER}."
        }
        failure {
            echo "Ali-Pipeline failed. Check the stage logs above."
        }
    }
}
