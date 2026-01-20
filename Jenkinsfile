pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/danduchakri14-source/repository.git',
                    credentialsId: 'github-creds'
            }
        }
        stage('Run Script') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'chmod +x check_ip.sh && ./check_ip.sh'
                    } else {
                        bat 'powershell -ExecutionPolicy Bypass -File check_ip.ps1'
                    }
                }
            }
        }
    }
}
