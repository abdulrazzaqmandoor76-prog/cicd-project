pipeline {
    agent any

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_TOKEN    = 'sqa_a990a558381ee8fbd78086a1d7af7ad59592b6d0'
    }

    stages {
        stage('SonarQube Scan') {
            steps {
                sh '''
                    docker run --rm \
                      --network host \
                      -e SONAR_HOST_URL="$SONAR_HOST_URL" \
                      -e SONAR_TOKEN="$SONAR_TOKEN" \
                      -e SONAR_SCANNER_OPTS="-Xmx256m" \
                      -v "$(pwd):/usr/src" \
                      sonarsource/sonar-scanner-cli \
                      -Dsonar.projectKey=my-docker-app \
                      -Dsonar.sources=. \
                      -Dsonar.exclusions="**/*.js,**/*.jsx,**/*.ts,**/*.tsx,**/*.css,**/*.scss,**/*.html" \
                      -Dsonar.lang.patterns.js="" \
                      -Dsonar.lang.patterns.ts="" \
                      -Dsonar.lang.patterns.css=""
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-docker-app:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f my-docker-app || true
                    docker run -d --name my-docker-app -p 8081:80 my-docker-app:${BUILD_NUMBER}
                    docker ps
                '''
            }
        }
    }
}
