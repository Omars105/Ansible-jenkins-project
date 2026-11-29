pipeline {
    agent any
    stages {
        stage("copy files to ansible server") {
            steps {
                script {
                    echo "copying all neccessary files to ansible control node"
                    sshagent(['ansible-server-key']) {
                        sh "scp -r -o StrictHostKeyChecking=no ansible root@172.17.0.1:/home/omar"

                        withCredentials([sshUserPrivateKey(credentialsId: 'ec2-private-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
                            sh 'scp -o StrictHostKeyChecking=no $keyfile root@172.17.0.1:/home/omar/ssh-key.pem'
                        }
                    }
                }
            }
        }
        stage("execute ansible playbook") {
            steps {
                script {
                    echo "calling ansible playbook to config ec2-instance"
                    def remote = [:]
                    remote.name = "ansible-server"
                    remote.host = "172.17.0.1"
                    remote.allowAnyHosts = true

                    withCredentials([sshUserPrivateKey(credentialsId: 'ansible-server-key', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
                        remote.user = user
                        remote.identityFile = keyfile

                        sshCommand remote: remote, command: "source /root/ansible-venv/bin/activate && chmod 400 /home/omar/ssh-key.pem && cd /home/omar/ansible && ansible-playbook docker-deploy.yaml"
                    }
                }
            }
        }
    }
}