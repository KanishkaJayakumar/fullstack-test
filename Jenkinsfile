pipeline {
  agent any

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

    stage('Build Docker Images') {
      steps {
        sh 'docker-compose build'
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKER_TOKEN')]) {
          sh '''
          echo "$DOCKER_TOKEN" | docker login -u kanishkapriya --password-stdin
          docker-compose push
          '''
        }
      }
    }

    stage('Deploy to EC2') {
      steps {
        sh '''
        docker-compose down || true
        docker-compose pull
        docker-compose up -d
        '''
      }
    }
  }
}
