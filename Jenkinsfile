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
}