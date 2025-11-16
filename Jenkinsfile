pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'mvn -B -DskipTests package'
      }
    }
    stage('Test') {
      steps {
        echo 'Tests passed (simulated)'
      }
    }
    stage('Deploy') {
      steps {
        echo 'Deploy step (simulate docker push/deploy)'
      }
    }
  }
}