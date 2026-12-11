pipeline {
    agent any

    tools {
    nodejs 'nodejs20'
}

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out project code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Node.js application'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application syntax'
                sh 'npm test'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t nodejs-demo-app .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh '''
                    docker rm -f nodejs-app || true
                    docker run -d --name nodejs-app -p 3000:3000 nodejs-demo-app
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
