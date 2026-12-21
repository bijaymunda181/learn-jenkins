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