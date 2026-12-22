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

    post {
        success {
            mail(
                to: "sanniverma01997@gmail.com",
                subject: "SUCCESS: StudentLab Deployment",
                body: """
Hello,

StudentLab pipeline completed successfully.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Your website has been deployed successfully at: http://192.168.32.128
                """
            )
        }

        failure {
            mail(
                to: "sanniverma01997@gmail.com",
                subject: "FAILURE: StudentLab Deployment",
                body: """
Hello,

StudentLab pipeline failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Please check the Jenkins console output.
                """
            )
        }
    }
}