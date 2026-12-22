pipeline {
    agent any
    stages {
        stage('download source code') {
            steps {
                git(
                    url: 'https://github.com',
                    branch: 'main',
                    credentialsId: 'githubcred'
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
                    rsync -av --delete ./ root@192.168.120.129:/var/lib/docker/volumes/apachevol/_data
                """
            }
        }
        stage('verify deployment') {
            steps {
                sh """
                    curl -f http://192.168.120.129:8081
                """
            }
        }
    }
}
pipeline {
    agent any

    stages {
        stage('download source code') {
            steps {
                git(
                    url: 'https://github.com',
                    branch: 'main'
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
                    rsync -av --delete --exclude='.git' --exclude='Jenkinsfile' ./ root@192.168.32.128:/var/lib/docker/volumes/apachevol/_data/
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
