pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/MohsinDevOps552/jenkins_ci.git'
            }
        }

        stage('Verify Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Run App') {
            steps {
                sh 'python3 app.py'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'python3 test_app.py'
            }
        }
    }

    post {
        success {
            echo 'CI SUCCESS ✅'
        }

        failure {
            echo 'CI FAILED ❌'
        }
    }
}
