
pipeline {
    agent any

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
                echo 'Creating Digital Banking Docker Image'
                sh 'docker build -t digital-banking-system:1.0 .'
            }
        }
    }
}

