
pipeline {
    agent {
        node {
            label 'node-1'
        }
    }

    environment {
        TEST_URL = "google.com"
    }
     options {
            ansiColor('xterm')
        }

    stages {
        stage('Compile') {
            steps {
                echo "${TEST_URL}"

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'devopstest',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USR'
                    )
                ]) {
                    sh '''
                        ansible -i 172.31.22.185, all \
                        -u "$SSH_USR" \
                        --private-key="$SSH_KEY" \
                        -m ping
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'post'
        }
    }
}
