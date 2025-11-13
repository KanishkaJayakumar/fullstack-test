pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        AWS_CREDENTIALS = credentials('aws-access')
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/KanishkaJayakumar/fullstack-test.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker-compose build'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh '''
                echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin
                docker tag fullstack-app-backend <your-dockerhub-username>/fullstack-backend:latest
                docker tag fullstack-app-frontend <your-dockerhub-username>/fullstack-frontend:latest
                docker push <your-dockerhub-username>/fullstack-backend:latest
                docker push <your-dockerhub-username>/fullstack-frontend:latest
                '''
            }
        }

        stage('Deploy to AWS') {
            steps {
                sshagent(['aws-ec2-key']) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no ec2-user@<EC2_PUBLIC_IP> "
                    docker login -u <your-dockerhub-username> -p <password> &&
                    docker pull <your-dockerhub-username>/fullstack-backend:latest &&
                    docker pull <your-dockerhub-username>/fullstack-frontend:latest &&
                    docker-compose down &&
                    docker-compose up -d"
                    '''
                }
            }
        }
    }
}
