pipeline {
    agent any

    environment {
        IMAGE_NAME = "srikantheggoju/bookstore"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Srikantheggoju/bookstore-app.git'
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
                withDockerRegistry(
                    [credentialsId: 'dockerhub-creds',
                    url: '']
                ) {
                    script {
                        docker.image("${IMAGE_NAME}:${IMAGE_TAG}").push()
                    }
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                sh '''
                rm -rf gitops

                git clone https://github.com/srikantheggoju/bookstore-gitops.git gitops

                sed -i "s/tag:.*/tag: \\"${BUILD_NUMBER}\\"/" \
                gitops/helm/bookstore/values.yaml

                cd gitops

                git config user.email "jenkins@gmail.com"
                git config user.name "jenkins"

                git add .

                git commit -m "Updated image tag ${BUILD_NUMBER}"

                git push
                '''
            }
        }
    }
}
