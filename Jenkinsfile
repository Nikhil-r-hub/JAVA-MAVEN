pipeline {
    agent any

    stages {

        stage('Install Git (if missing)') {
            steps {
                echo 'Checking Git installation...'
                sh '''
                    if ! command -v git >/dev/null 2>&1; then
                        echo "Git not found. Installing..."
                        sudo yum install -y git
                    else
                        echo "Git already installed: $(git --version)"
                    fi
                '''
            }
        }

        stage('Install Maven (if missing)') {
            steps {
                echo 'Checking Maven installation...'
                sh '''
                    if ! command -v mvn >/dev/null 2>&1; then
                        echo "Maven not found. Installing..."
                        sudo yum install -y maven
                    else
                        echo "Maven already installed: $(mvn -version | head -n 1)"
                    fi
                '''
            }
        }

        stage('Clone Code from SCM') {
            steps {
                echo 'Cloning code from GitHub'
                git branch: 'main', changelog: false, url: 'https://github.com/Spytroxx/hellojava.git'
            }
        }

        stage('Build WAR') {
            steps {
                echo 'Building WAR file'
                sh '''
                    mvn clean package
                    ls -l target
                '''
            }
        }

        stage('Send WAR file to Ansible Server') {
            steps {
                echo 'Copying WAR file to Ansible Server...'
                sshagent(['ansible']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ansible@172.31.11.201 "mkdir -p /tmp/deploy"
                        scp -o StrictHostKeyChecking=no target/*.war ansible@172.31.11.201:/tmp/deploy/
                        ssh -o StrictHostKeyChecking=no ansible@172.31.11.201 "sudo cp /tmp/deploy/*.war /etc/ansible/playbooks/"
                    '''
                }
            }
        }
    
 stage('Run Ansible Playbook') {
            steps {
                echo 'Executing Ansible Playbook on Ansible Server...'
                sshagent(['ansible']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ansible@172.31.11.201 "ansible-playbook /etc/ansible/playbooks/tomcat.yml"
                    '''
                }
            }
        }
    }
}