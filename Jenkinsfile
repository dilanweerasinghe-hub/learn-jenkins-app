pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
            }
        }
        steps {
            echo 'Hello, this is a docker image'
            sh 'ls -la'
            sh 'node --version'
            sh 'npm --version'
            sh 'npm ci'
            sh 'npm run build'
         }
        }
    }
}


