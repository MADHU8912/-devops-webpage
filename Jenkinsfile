pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'dir'
            }
        }

        stage('Build Report') {
            steps {
                echo 'Files checked successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment completed'
            }
        }
    }

    post {
        always {
            echo 'Job done'
        }
    }
}
