pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                echo "Cloning repository"
            }
        }

        stage('Build') {
            steps {
                sh 'echo Build Started'
            }
        }

        stage('Test') {
            steps {
                sh 'echo Running tests'
            }
        }

        stage('Info') {
            steps {
                sh 'date'
                sh 'hostname'
            }
        }

    }
}
