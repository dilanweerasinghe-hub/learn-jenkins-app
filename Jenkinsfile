pipeline {
    agent any

    environment {
        REACT_APP_VERSION = "1.0.$BUILD_ID"
        APP_NAME = 'learnjenkinsapp'
        AWS_DEFAULT_REGION = 'eu-west-2'
        AWS_ECS_CLUSTER = 'Devcluster'
        AWS_ECS_SERVICE_PROD = 'LearnJenkinsApp-TaskDefinition-Prod-service-Prod'
        AWS_ECS_TD_PROD = 'LearnJenkinsApp-TaskDefinition-Prod'
        AWS_DOCKER_REGISTRY = '588408535763.dkr.ecr.eu-west-2.amazonaws.com'

    }

    stages {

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


        stage('Build Docker image') {
            agent {
                docker {
                    image 'my-aws-cli'
                    args "-u root --entrypoint='' -v /var/run/docker.sock:/var/run/docker.sock"
                    reuseNode true
                }
            }
            steps {
              withCredentials([usernamePassword(credentialsId: 'AWS-Access-key', passwordVariable: 'AWS_SECRET_ACCESS_KEY', usernameVariable: 'AWS_ACCESS_KEY_ID')]) {
                sh 'env | grep "^DOCKER_" || true'
                sh 'docker info'
                sh 'docker build -t $AWS_DOCKER_REGISTRY/$APP_NAME:$REACT_APP_VERSION .'
                sh 'aws ecr get-login-password  | docker login --username AWS --password-stdin  $AWS_DOCKER_REGISTRY'
                sh 'docker push $AWS_DOCKER_REGISTRY/$APP_NAME:$REACT_APP_VERSION'
            }
            }
        }

        stage('Deploy to AWS') {
            agent {
                docker {
                    image 'my-aws-cli'
                    args "--entrypoint=''"
                    reuseNode true
                }
            }

            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'AWS-Access-key',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY',
                    usernameVariable: 'AWS_ACCESS_KEY_ID'
                )]) {
                    sh '''
                        aws --version

                        sed -i "s/#APP_VERSION#/$REACT_APP_VERSION/g" task-definition-prod.json

                        LATEST_TD_REVISION=$(aws ecs register-task-definition --cli-input-json file://task-definition-prod.json | jq '.taskDefinition.revision')

                        aws ecs update-service --cluster $AWS_ECS_CLUSTER --service $AWS_ECS_SERVICE_PROD --task-definition $AWS_ECS_TD_PROD:$LATEST_TD_REVISION

                        aws ecs wait services-stable --cluster $AWS_ECS_CLUSTER --services $AWS_ECS_SERVICE_PROD
                    '''
                }
            }
        }
    }
}



