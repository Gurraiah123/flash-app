pipeline {
    agent { label 'linux' }

    stages {
        stage('Clone') {
            steps {
               git branch: 'main', url: 'https://github.com/Gurraiah123/flash-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                source venv/bin/activate
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run App') {
            steps {
                sh '''
                nohup python3 app.py > output.log 2>&1 &
                '''
            }
        }
    }
}
