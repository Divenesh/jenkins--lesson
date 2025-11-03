pipeline {
    agent any
    environment {
        IMAGE_NAME = 'test/image'
        CONTAINER_NAME = 'test-container'
    }
    stages {
        stage('Build') {
            steps {
                sh "docker build -t $IMAGE_NAME:latest ."
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin
                        docker push $IMAGE_NAME:latest
                        docker logout
                    '''
                }
            }
        }
        stage('Deploy Container') {
            steps {
                sh '''
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true
                    docker run -d --name $CONTAINER_NAME -p 8085:8085 $IMAGE_NAME:latest
                '''
            }
        }
    }
}