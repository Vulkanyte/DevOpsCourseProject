pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    environment {
        DOCKER_USER = 'vulkanyte'
        IMAGE_NAME  = 'myapp'
        IMAGE_TAG   = "${BUILD_NUMBER}"
        FULL_IMAGE  = "docker.io/${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Branch: ${env.GIT_BRANCH}"
                bat 'git log -1 --oneline'
                bat 'dir'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %FULL_IMAGE% .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'DH_USER',
                                 passwordVariable: 'DH_PASS')]) {
                    bat 'echo %DH_PASS%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker push %FULL_IMAGE%'
                    bat 'docker logout'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    bat 'powershell -Command "(Get-Content k8s\\deployment.yaml) -replace \'IMAGE_TAG\',\'%IMAGE_TAG%\' | Set-Content k8s\\deployment.yaml"'
                    bat 'kubectl apply -f k8s/'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    bat 'kubectl rollout status deployment/myapp --timeout=120s'
                    bat 'kubectl get pods'
                    bat 'kubectl get services'
                }
            }
        }
    }
}
