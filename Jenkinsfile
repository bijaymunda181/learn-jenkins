pipeline {
//    agent any
agent { node { label 'node-1' } }
environment {
TEST_URL = "google.com"
SSH = credentials("devopstest")
}

    stages {
        stage('Compile') {
            steps {
                //echo 'Hello World'
                //error 'this is an error'
                echo TEST_URL
                echo SSH
                sh 'env'
                sh 'ansible -i 172.31.22.185, all -e ansible_user=${SSH_USR} -e --private-key=/path/to/private-key -m ping'
            }
        }

    }

  post {
    always {
        echo 'post'
        // send Email
       // Trigger some other job
      // update some JIRA status about the build.
    }
}
}