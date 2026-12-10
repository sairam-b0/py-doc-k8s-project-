pipeline{
  agent any
  stages{
    stage('ContDown'){
      steps{
        git 'https://github.com/sairam-b0/py-doc-k8s-project-.git'
      }
    }
    stage('ContInstall'){
      steps{
        sh 'pip install -r requirements.txt'
      }
    }
    stage('contiBuild'){
      steps{
        sh 'docker build -t sairam600582/my-app .'
      }
    }
  }
}