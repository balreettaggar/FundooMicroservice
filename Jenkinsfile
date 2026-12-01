
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_NAMESPACE = 'balreetttaggar'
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
    }

    post {
        success {
            echo 'All three Fundoo images built and pushed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
