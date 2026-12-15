pipeline {
    agent any

    environment {
        IMAGE_NAME = "srikantheggoju/bookstore"
        IMAGE_TAG = "${BUILD_NUMBER}"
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
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub') {

                        docker.image("${IMAGE_NAME}:${IMAGE_TAG}").push()

                        docker.image("${IMAGE_NAME}:${IMAGE_TAG}").push('latest')
                    }
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'gittoken',
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_TOKEN'
                    )
                ]) {

                    sh '''
                    rm -rf gitops

                    git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/Srikantheggoju/bookstore-gitops.git gitops

                    sed -i "s|tag: .*|tag: \\"${BUILD_NUMBER}\\"|g" gitops/helm/bookstore/values.yaml

                    cd gitops

                    git config user.email "jenkins@local.com"
                    git config user.name "jenkins"

                    git remote set-url origin https://${GIT_USER}:${GIT_TOKEN}@github.com/Srikantheggoju/bookstore-gitops.git

                    echo "----- REMOTE URL -----"
                    git remote -v

                    echo "----- CURRENT BRANCH -----"
                    git branch

                    git add .

                    git commit -m "Updated image tag to ${BUILD_NUMBER}" || true

                    git push origin main
                    '''
                }
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            cleanWs()
        }
    }
}
