pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t task2-app:${BUILD_NUMBER} .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Application'
                sh '''
                    docker run -d --name task2-test -p 8082:80 task2-app:${BUILD_NUMBER}
                    sleep 3
                    curl -f http://localhost:8082
                    docker rm -f task2-test
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
                sh '''
                    docker rm -f task2-app || true
                    docker run -d --name task2-app -p 8081:80 task2-app:${BUILD_NUMBER}
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
