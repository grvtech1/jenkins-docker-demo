pipeline {
    agent any
    
    stages {
        stage('Build Image') {
            steps {
                echo 'Building the Docker Image...'
                // This command runs on your laptop via the socket mount!
                sh 'docker build -t my-jenkins-app .'
            }
        }
        stage('Test Image') {
            steps {
                echo 'Testing if image exists...'
                sh 'docker images | grep my-jenkins-app'
            }
        }
        stage('Deploy (Simulated)') {
            steps {
                echo 'Deploying container...'
                // Stop old one if running (ignore error if not)
                sh 'docker stop demo-site || true'
                sh 'docker rm demo-site || true'
                // Run new one on port 8099
                sh 'docker run -d -p 8099:80 --name demo-site my-jenkins-app'
            }
        }
    }
}
