pipeline {
    agent any

    stages {

        stage('Clone GitHub') {
            steps {
                git 'YOUR_GITHUB_REPO_LINK'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t mywebsite .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d -p 8082:80 mywebsite'
            }
        }
    }
}
