
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code source récupéré depuis GitHub'
            }
        }

        stage('Build Detection') {
            steps {
                sh 'docker build -t plantai-detection:1.0 ./backend/agent-detection'
            }
        }

        stage('Build Traitement') {
            steps {
                sh 'docker build -t plantai-traitement:1.0 ./backend/agent-traitement'
            }
        }

        stage('Verification') {
            steps {
                sh 'docker images'
                echo 'Les deux images Docker ont été construites.'
            }
        }
    }
}
