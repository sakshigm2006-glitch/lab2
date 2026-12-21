
pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/sakshigm2006-glitch/lab2.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building lab2 project'
            }
        }

        stage('Run Python') {
            steps {
                sh 'python3 first.py'
            }
        }
    }
}
