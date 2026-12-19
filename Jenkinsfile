pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Starting Maven Build'
                bat 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application Deployment Completed'
            }
        }
    }
}