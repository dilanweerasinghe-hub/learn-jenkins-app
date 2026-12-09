pipeline {
    agent any

    stages {
        /*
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
        }*/
        stage('Test') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
        steps {
            echo 'Hello this is the test stage!'
            sh 'npm test'
        }
        }

            stage('E2E') {
            agent {
                docker {
                    image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                    reuseNode true
                    
                }
            }
        steps {
            echo 'Hello this is the test stage!'
            sh 'npm install serve'
            sh 'node_modules/.bin/serve -s build &'
            sh 'sleep 10' 
            sh 'npx playwright test'
        }
        }
    }
    post {
        /*
        hello this is a comment
        */
        always {
            junit 'test-results/junit.xml'
        }
    }
}


