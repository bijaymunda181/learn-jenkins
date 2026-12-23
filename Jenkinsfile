//
// pipeline {
//     agent {
//         node {
//             label 'node-1'
//         }
//     }
//
//     environment {
//         TEST_URL = "google.com"
//     }
//      options {
//             ansiColor('xterm')
//         }
//
//      parameters {
//              string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
//
//              text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
//
//              booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
//
//              choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
//
//              password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
//          }
//
//          triggers { pollSCM('*/1 * * * *') }
//
//          tools {
//                  maven 'maven'
//              }
//
//
//
//     stages {
//         stage('Example') {
//
//                 steps {
//
//                     echo "Hello ${params.PERSON}"
//
//                     echo "Biography: ${params.BIOGRAPHY}"
//
//                     echo "Toggle: ${params.TOGGLE}"
//
//                     echo "Choice: ${params.CHOICE}"
//
//                     echo "Password: ${params.PASSWORD}"
//                 }
//             }
//         stage('Compile') {
//                // input {
//                //         message "Should we continue?"
//                //         ok "Yes, we should."
//                //         }
//
//
//                 when {
//                   branch 'production'
//                 }
//
//             steps {
//                 echo "${TEST_URL}"
//
//                 withCredentials([
//                     sshUserPrivateKey(
//                         credentialsId: 'devopstest',
//                         keyFileVariable: 'SSH_KEY',
//                         usernameVariable: 'SSH_USR'
//                     )
//                 ]) {
//                     sh '''
//                         ansible -i 172.31.22.185, all \
//                         -u "$SSH_USR" \
//                         --private-key="$SSH_KEY" \
//                         -m ping
//                     '''
//                     sh 'mvn --version'
//                 }
//             }
//         }
//     }
//
//     post {
//         always {
//             echo 'post'
//         }
//     }
// }


// pipeline {
//     agent any
//     stages {
//         stage('Non-Parallel Stage') {
//             steps {
//                 echo 'This stage will be executed first.'
//             }
//         }
//         stage('Parallel Stage') {
//
//             failFast true
//             parallel {
//                 stage('Branch A') {
//
//                     steps {
//                         echo "On Branch A"
//                     }
//                 }
//                 stage('Branch B') {
//
//                     steps {
//                         echo "On Branch B"
//                     }
//                 }
//                 stage('Branch C') {
//
//                     stages {
//                         stage('Nested 1') {
//                             steps {
//                                 echo "In stage Nested 1 within Branch C"
//                             }
//                         }
//                         stage('Nested 2') {
//                             steps {
//                                 echo "In stage Nested 2 within Branch C"
//                             }
//                         }
//                     }
//                 }
//             }
//         }
//     }
// }
  def x = 10
  env.y = 20
  def samplef() {
  print "XYZ Function"
  }
node('node-1') {
  if (x>10) {
    stage('Test') {
      print x
      sh 'echo y - ${y}'
      samplef()
  }
  }
  else {
    stage('Test1') {
      samplef()
      }
}
}