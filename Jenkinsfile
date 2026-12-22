
pipeline {
    agent any
    stages {
        stage('download source code') {
            steps {
                git(
                    url: 'https://github.com/sanni-githu/studentlab.git/',
                    branch: 'main',
                    credentialsld: 'githubcred'
                )
            }
        }
        stage('listing the data') {
            steps {
                sh 'ls -a'
            }
        }
        stage('docker container data') {
            steps {
                sh """
                    rsync -av --delete ./ root@192.168.32.128:/var/lib/docker/volumes/apachevol/_data
                """
            }
        }
        stage('verify deployment') {
            steps {
                sh """
                    curl -f http://192.168.32.128:80
                """
            }
        }
    }
}