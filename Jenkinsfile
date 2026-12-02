pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Trivy Source Scan') {
            steps { bat 'trivy fs --severity HIGH,CRITICAL --exit-code 0 .' }
        }
        stage('Docker Build') {
            steps { bat 'docker build -t myapp:latest .' }
        }
        stage('Trivy Image Scan') {
            steps { bat 'trivy image --severity HIGH,CRITICAL --exit-code 0 myapp:latest' }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS')]) {
                    bat 'echo %DH_PASS%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker tag myapp:latest %DH_USER%/myapp:latest'
                    bat 'docker push %DH_USER%/myapp:latest'
                }
            }
        }
        stage('Deploy') {
            steps {
                bat(script: 'docker rm -f flask-app', returnStatus: true)
                bat 'docker run -d --name flask-app -p 5000:5000 myapp:latest'
            }
        }
        stage('Verify') {
            steps {
                bat 'ping -n 6 127.0.0.1 > nul'
                bat 'curl -f http://localhost:5000'
            }
        }
    }
}
