pipeline {
    agent any

    environment {
        NETLIFY_SITE_ID = '8861042c-9bc9-40d6-9428-1de5e5dae47d'
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
        REACT_APP_VERSION = "1.0.$BUILD_ID"
        AWS_DEFAULT_REGION = "eu-west-2"
    }

    stages {

        stage('Docker') {
            steps {
                sh 'docker build -t my-playwright .'
            }
        }

               stage('Deploy to AWS') {
            agent {
                docker {
                    image 'amazon/aws-cli'
                    args "--entrypoint=''"
                    reuseNode true 
                }
            }


            steps {
                withCredentials([usernamePassword(credentialsId: 'AWS-Access-key', passwordVariable: 'AWS_SECRET_ACCESS_KEY', usernameVariable: 'AWS_ACCESS_KEY_ID')]) {
                
                sh 'aws --version'
                sh 'aws ecs register-task-definition --cli-input-json file://task-definition-prod.json'
                sh 'aws ecs update-service --cluster Devcluster --service LearnJenkinsApp-TaskDefinition-Prod-service-Prod --task-definition LearnJenkinsApp-TaskDefinition-Prod:3'
                }
            }
        }

        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    ls -la
                    node --version
                    npm --version
                    npm ci
                    npm run build
                    ls -la
                '''
            }
        }
    }
}
 



