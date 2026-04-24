pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                  https://github.com/edcomio/jenkins-demo.git             
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
    }
}
