#!/usr/bin/env groovy

pipeline {
    agent any
    stages {
        stage('build app') {
            steps {
               script {
                   echo "building the application..."
               }
            }
        }
        stage('build image') {
            steps {
                script {
                    echo "building the docker image..."
                }
            }
        }
        stage('deploy') {
            environment {
                AWS_ACCESS_KEY_ID = credentials('jenkins_aws_access_key_id')
                AWS_SECRET_ACCESS_KEY = credentials('jenkins-aws_secret_access_key')
            }
            steps {
                script {
                   echo 'deploying docker image...'
                   sh '''
  echo "key set: ${AWS_ACCESS_KEY_ID:+yes}  secret set: ${AWS_SECRET_ACCESS_KEY:+yes}  token set: ${AWS_SESSION_TOKEN:+yes}"
  which aws-iam-authenticator && aws-iam-authenticator version
  aws-iam-authenticator token -i demo-cluster | head -c 100
'''
                   sh 'kubectl create deployment nginx-deployment --image=nginx'
                }
            }
        }
    }
}