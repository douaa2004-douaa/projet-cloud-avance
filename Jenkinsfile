pipeline {
  agent any
  environment {
    IMAGE = "do3do3/projet-cloud"
    TAG = "${BUILD_NUMBER}"
  }
  options { timeout(time: 15, unit: 'MINUTES') }
  triggers { pollSCM('H/2 * * * *') }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps { sh 'docker build -t $IMAGE:$TAG app/' }
    }
    stage('Test') {
      steps {
        sh '''
          docker rm -f test-web || true
          docker run -d --name test-web -p 8082:80 $IMAGE:$TAG
          sleep 3
          curl -f localhost:8082
        '''
      }
    }
    stage('Push Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
          sh 'echo $PASS | docker login -u $USER --password-stdin'
          sh 'docker push $IMAGE:$TAG'
          sh 'docker tag $IMAGE:$TAG $IMAGE:latest && docker push $IMAGE:latest'
        }
      }
    }
    stage('Deploy Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/'
        sh 'kubectl set image deployment/web web=$IMAGE:$TAG -n projet-cloud'
        sh 'kubectl rollout status deployment/web -n projet-cloud --timeout=120s'
      }
      post {
        failure { sh 'kubectl rollout undo deployment/web -n projet-cloud' }
      }
    }
  }
  post {
    always  { sh 'docker rm -f test-web || true' }
    success { echo "Pipeline réussi : $IMAGE:$TAG déployé" }
    failure { echo "Pipeline échoué : voir les logs du stage en rouge" }
  }
}
