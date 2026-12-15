pipeline {
    agent any

    environment {
        IMAGE_NAME = "srikantheggoju/bookstore"
        IMAGE_TAG = "${BUILD_NUMBER}"
        GITOPS_REPO = "https://github.com/Srikantheggoju/bookstore-gitops.git"
    }

    stages {

        stage('Verify Workspace') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {

                        docker.image("${IMAGE_NAME}:${IMAGE_TAG}").push()

                        docker.image("${IMAGE_NAME}:${IMAGE_TAG}").push("latest")
                    }
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'gittoken',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_TOKEN'
                    )
                ]) {

                    sh """
                    rm -rf gitops

                    git clone https://${GIT_USERNAME}:${GIT_TOKEN}@github.com/Srikantheggoju/bookstore-gitops.git gitops

                    sed -i 's/tag:.*/tag: "${BUILD_NUMBER}"/' gitops/helm/bookstore/values.yaml

                    cd gitops

                    git config user.email "jenkins@local.com"
                    git config user.name "Jenkins"

                    git add .

                    git commit -m "Update image tag to ${BUILD_NUMBER}" || true

                    git push origin main
                    """
                }
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully'
        }

        failure {
            echo '❌ Pipeline failed'
        }

        always {
            cleanWs()
        }
    }
}
