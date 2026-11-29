pipeline {
    agent any
    stages{
        stage("copy files to ansible server") {
          steps{
            script{
                echo "copying all neccessary files to ansible control node"
                sshagent(['ansible-server-key']) {
                  sh "scp -r -o StrictHostKeyChecking=no ansible root@172.17.0.1:/home/omar"

                  withCredentials([sshUserPrivateKey(credentialsId: 'ec2-private-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {

                    sh "scp ${keyfile} root@172.17.0.1:/home/omar/ssh-key.pem"
                  }
                }
            }
          }
        }
    }
}