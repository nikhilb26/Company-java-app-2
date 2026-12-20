pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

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
                bat 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application Deployment Completed'
            }
        }
    }
}