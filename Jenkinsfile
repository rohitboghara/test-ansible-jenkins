pipeline {
    agent any

    stages {
        stage('Run Ansible Locally') {
            steps {
                withCredentials([string(credentialsId: 'BECOME_PASS_ID', variable: 'BECOME_PASS')]) {
                    sh '''
                        echo "🚀 Running Ansible playbook with become password..."

                        ansible-playbook -i inventory.ini  playbook.yml \
                            --extra-vars "ansible_become_pass=${BECOME_PASS}"

                        echo "✅ Ansible execution completed successfully."
                    '''
                }
            }
        }
    }
}

