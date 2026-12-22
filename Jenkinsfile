pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Kiem tra source') {
      steps {
        sh 'ls -la'
        sh 'test -f vote/Dockerfile'
        sh 'test -f result/Dockerfile'
        sh 'test -f worker/Dockerfile'
      }
    }
  }
}