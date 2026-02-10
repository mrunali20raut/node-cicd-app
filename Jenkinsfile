pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/mrunali20raut/node-cicd-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                pm2 stop node-app || exit 0
                pm2 start app.js --name node-app
                '''
            }
        }
    }
}
