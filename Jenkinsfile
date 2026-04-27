pipeline {
    agent { label 'docker-agent' }

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/Gurraiah123/flash-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("flask-app")
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    sh 'docker rm -f flask-container || true'
                    sh 'docker run -d -p 5000:5000 --name flask-container flask-app'
                }
            }
        }
    }
}
