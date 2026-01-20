pipeline {


    agent any   // Runs on any available Ubuntu/Linux agent


    stages {


        stage('Checkout') {


            steps {


                // Clone your GitHub repository


                git branch: 'main', url: 'https://github.com/danduchakri14-source/respository.git'


            }


        }


        stage('Run Script') {


            steps {


                // Ensure script is executable


                sh 'chmod +x my jenkins .sh'


                // Run the script


                sh './my jenkins.sh'


            }


        }


    }


    post {


        success {


            echo 'Pipeline executed successfully!'


        }


        failure {


            echo 'Pipeline failed!'


        }


    }


}
 
