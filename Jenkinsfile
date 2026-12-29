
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

        stage('Publish Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKERHUB_PASSWORD" | docker login \
                            -u "$DOCKERHUB_USERNAME" --password-stdin

                        docker tag plantai-detection:1.0 \
                            "$DOCKERHUB_USERNAME/plantai-detection:1.0"

                        docker tag plantai-traitement:1.0 \
                            "$DOCKERHUB_USERNAME/plantai-traitement:1.0"

                        docker push "$DOCKERHUB_USERNAME/plantai-detection:1.0"

                        docker push "$DOCKERHUB_USERNAME/plantai-traitement:1.0"

                        docker logout
                    '''
                }
            }
        }

        stage('Verification') {
            steps {
                sh 'docker images'
                echo 'Les images PlantAI ont été publiées sur Docker Hub.'
            }
        }

stage('Deploy to Kubernetes') {
    steps {
        withCredentials([
            file(
                credentialsId: 'kubeconfig-plantai',
                variable: 'KUBECONFIG'
            )
        ]) {
            sh '''
                echo "Deployment de PlantAI sur Kubernetes"

                kubectl get deployments

                kubectl apply -f k8s/plantai.yaml

                kubectl rollout restart deployment/agent-traitement
                kubectl rollout restart deployment/agent-detection

                kubectl rollout status deployment/agent-traitement --timeout=300s
                kubectl rollout status deployment/agent-detection --timeout=300s
            '''
        }
    }
}

    }
}
