pipeline {
    agent any

     stage('Build of cloudprogram'){
            steps{
            sh 'javac HelloWorld.java'
            }
        }
        stage('Run'){
            steps{
            sh 'java HelloWorld'
            }
        }
  
    }
}

