pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/feature']],
                    extensions: [],
                    userRemoteConfigs: [[
                        credentialsId: 'GitCred',
                        url: 'git@github.com:Subhash-Rokkala/devops-static-app.git'
                    ]]
                )
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t frontend-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker rm -f frontendContainer || true'
                sh 'docker run -d --name frontendContainer -p 4000:80 frontend-app'
            }
        }
    }
}
