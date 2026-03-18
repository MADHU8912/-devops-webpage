pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/devops-webpage.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }

        stage('Build Report') {
            steps {
                bat 'echo Build Report > report.txt'
                bat 'echo Project: DevOps Web Page >> report.txt'
                bat 'echo Status: SUCCESS >> report.txt'
                bat 'type report.txt'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment handled by GitHub Pages / GitHub Actions'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}