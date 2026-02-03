pipeline {
  agent any
  
  stages {
    stage('Docker Login and Push') {
      steps {
                // Bind the credentials to DOCKER_USER and DOCKER_PWD environment variables
          withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PWD', usernameVariable: 'DOCKER_USER')]) {
            sh 'docker login -u $DOCKER_USER -p $DOCKER_PWD'
            sh 'docker push rajh20/first-maven-app:latest'
          }
      }
    }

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
