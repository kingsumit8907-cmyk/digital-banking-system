

pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = 'sumitadmdindocker'
        IMAGE_NAME = 'digital-banking-system'
    }

    stages {

        stage('Build') {
            steps {
                echo 'Building Digital Banking System'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Verify Artifact') {
            steps {
                echo 'Verifying generated JAR file'
                sh 'ls -lh target/*.jar'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Creating Docker Image'
                sh 'docker build -t $DOCKERHUB_USERNAME/$IMAGE_NAME:1.0 .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKERHUB_TOKEN')]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                        docker push "$DOCKERHUB_USERNAME/$IMAGE_NAME:1.0"
                        docker logout
                    '''
                }
            }
        }
    }
}

