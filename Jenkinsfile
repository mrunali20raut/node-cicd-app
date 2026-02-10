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
                echo Stopping old app (if running)...
                pm2 stop node-app || exit 0
                pm2 delete node-app || exit 0

                echo Starting app on port 3000...
                pm2 start app.js --name node-app
                '''
            }
        }

        stage('Verify App on Port 3000') {
            steps {
                bat '''
                echo Checking if app is reachable on http://localhost:3000
                powershell -Command "Invoke-WebRequest http://localhost:3000 -UseBasicParsing"
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Application is running! Open in browser: http://<JENKINS_IP>:3000'
        }
        failure {
            echo '❌ Application failed to start'
        }
    }
}
