
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_NAMESPACE = 'balreetttaggar'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Building images with tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build and Push Docker Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        trap 'docker logout || true' EXIT

                        echo "$DOCKERHUB_TOKEN" |
                            docker login -u "$DOCKERHUB_USER" --password-stdin

                        docker build \
                            -f Dockerfile.user \
                            -t "$DOCKERHUB_NAMESPACE/fundoo-user:$IMAGE_TAG" .

                        docker build \
                            -f Dockerfile.notes \
                            -t "$DOCKERHUB_NAMESPACE/fundoo-notes:$IMAGE_TAG" .

                        docker build \
                            -f Dockerfile.notification \
                            -t "$DOCKERHUB_NAMESPACE/fundoo-notification:$IMAGE_TAG" .

                        docker push "$DOCKERHUB_NAMESPACE/fundoo-user:$IMAGE_TAG"
                        docker push "$DOCKERHUB_NAMESPACE/fundoo-notes:$IMAGE_TAG"
                        docker push "$DOCKERHUB_NAMESPACE/fundoo-notification:$IMAGE_TAG"
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    set -eu

                    echo "Deploying Fundoo images with tag: $IMAGE_TAG"
                    kubectl set env deployment/user-deployment \
                        Kafka__BootstrapServers=kafka-service:9092 \
                        Kafka__Topic=fundoo.notifications

                    kubectl set env deployment/notification-deployment \
                        Kafka__BootstrapServers=kafka-service:9092 \
                        Kafka__GroupId=fundoo-notification-service \
                        Kafka__Topic=fundoo.notifications
                    kubectl set image deployment/user-deployment \
                        user-api=$DOCKERHUB_NAMESPACE/fundoo-user:$IMAGE_TAG

                    kubectl set image deployment/notes-deployment \
                        notes-api=$DOCKERHUB_NAMESPACE/fundoo-notes:$IMAGE_TAG

                    kubectl set image deployment/notification-deployment \
                        notification-api=$DOCKERHUB_NAMESPACE/fundoo-notification:$IMAGE_TAG

                    echo "Waiting for User API rollout..."
                    kubectl rollout status deployment/user-deployment --timeout=180s

                    echo "Waiting for Notes API rollout..."
                    kubectl rollout status deployment/notes-deployment --timeout=180s

                    echo "Waiting for Notification API rollout..."
                    kubectl rollout status deployment/notification-deployment --timeout=180s

                    echo "Verifying deployed images..."

                    kubectl get deployments \
                        user-deployment \
                        notes-deployment \
                        notification-deployment \
                        -o wide
                '''
            }
        }
    }

    post {-
        success {
            echo 'SUCCESS: All three Fundoo images built, pushed and deployed!'
        }

        failure {
            echo 'PIPELINE FAILED: Check the Jenkins console output.'
        }
    }
}
