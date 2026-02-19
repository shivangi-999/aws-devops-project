pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/shivangi-999/aws-devops-project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop devops-app || true
                docker rm devops-app || true
                docker run -d -p 80:80 --name devops-app devops-app
                '''
            }
        }
    }
}
