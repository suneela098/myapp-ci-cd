pipeline {
    agent any
    environment {
        DOCKER_IMAGE = "yourdockerhubusername/myapp:1.0"
    }
    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/yourusername/myapp-ci-cd.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(DOCKER_IMAGE)
                }
            }
        }
        stage('Test') {
            steps {
                echo "Testing the application..."
            }
        }
        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'docker-hub-credentials') {
                        docker.image(DOCKER_IMAGE).push()
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying application..."
                sh "docker run -d -p 5000:5000 ${DOCKER_IMAGE}"
            }
        }
    }
}
