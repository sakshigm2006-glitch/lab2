

pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sakshigm2006-glitch/lab2.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building lab2 project'
            }
        }

        stage('Run Python') {
            steps {
                bat 'python --version'
                bat 'python first.py'
            }
        }
    }
}
