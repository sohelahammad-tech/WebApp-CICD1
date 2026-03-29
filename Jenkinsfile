
pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/your-username/WebApp-CICD.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh 'sudo cp target/webapp.war /var/lib/tomcat9/webapps/'
                sh 'sudo systemctl restart tomcat9'
            }
        }

    }
}
