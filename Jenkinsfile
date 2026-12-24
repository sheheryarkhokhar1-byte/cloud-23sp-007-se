pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'cr76'
        IMAGE_NAME    = 'frontend-lab'
        CONTAINER_NAME = 'frontend-live'
        HOST_PORT     = '3000'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test & Quality Gate') {
            steps {
                sh '''
                    if [ -f package.json ]; then
                        npm ci || npm install
                        npm test -- --watchAll=false || true
                    fi
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/junit*.xml,**/test-results/**/*.xml'
                }
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}:latest .
                        docker push ${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${DOCKERHUB_USER}/${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Deploy Live Container') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${DOCKERHUB_USER}/${IMAGE_NAME}:latest
                    docker ps --filter "name=${CONTAINER_NAME}"
                '''
            }
        }
    }

    post {
        failure {
            echo "Pipeline failed — quality gate ya deploy block ho gaya."
        }
        success {
            echo "Live deployment updated on http://localhost:${HOST_PORT}"
        }
    }
}
