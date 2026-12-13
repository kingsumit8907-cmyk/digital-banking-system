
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
    }
}

