
pipeline {
    agent any

    stages {

        stage('Initialize') {
            steps {
                echo 'Starting Jenkins CI/CD Pipeline'
                echo "Build Number: ${BUILD_NUMBER}"
                echo "Job Name: ${JOB_NAME}"
            }
        }

        stage('Checkout') {
            steps {
                echo 'GitHub source code checkout completed'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting Build Stage'
                sh 'mkdir -p build'
                sh 'cp index.html build/'
                sh 'echo "Application build completed successfully"'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'
                sh 'test -f build/index.html'
                sh 'grep "Welcome to Jenkins CI/CD" build/index.html'
                sh 'echo "Application testing completed successfully"'
            }
        }

        stage('Package') {
            steps {
                echo 'Starting Package Stage'
                sh 'tar -czf application.tar.gz -C build .'
                sh 'ls -lh application.tar.gz'
            }
        }

        stage('Finish') {
            steps {
                echo 'Jenkins CI/CD Pipeline completed successfully'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL'
        }

        failure {
            echo 'BUILD FAILED - Please check Console Output'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
