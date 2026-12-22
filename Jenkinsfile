
pipeline {
    agent any
    stages {
        stage('download source code') {
            steps {
                git(
                    url: 'https://github.com/sanni-githu/studentlab.git/',
                    branch: 'main',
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
post {
        success {
            emailext(
                subject: "SUCCESS: StudentLab Deployment",
                body: """
Hello,

StudentLab pipeline completed successfully.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Your website has been deployed successfully at: http://192.168.32.128
                """,
                to: "sanniverma01997@gmail.com"
            )
        }

        failure {
            emailext(
                subject: "FAILURE: StudentLab Deployment",
                body: """
Hello,

StudentLab pipeline failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Please check the Jenkins console output.
                """,
                to: "sanniverma01997@gmail.com"
            )
        }
    }