pipeline {
//    agent any
agent { node { label 'node-1' } }

    stages {
        stage('Compile') {
            steps {
                echo 'Hello World'
                error 'this is an error'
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