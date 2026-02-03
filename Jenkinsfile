pipeline {
  agent any
  
  stages {
  
    stage('Checkout') { 
      steps { 
        checkout scm 
      }
    }
    
    stage('Build') {
      steps { 
        sh 'mvn clean package' 
      } 
    }
    
    stage('Docker Build') { 
      steps { 
        sh 'docker build -t javaapp:1 .' 
        sh 'docker run -p 3000:300 javaapp:1'
      } 
    }
    
    stage('Deploy Swarm') { 
      steps { 
        sh 'docker stack deploy -c docker-compose.yml java_stack' 
      } 
    }
  }
}
