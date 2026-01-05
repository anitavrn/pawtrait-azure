pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'pawtrait-app'
        DOCKER_TAG   = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checkout source code'
                checkout scm
            }
        }

        stage('PHP Syntax Check') {
            steps {
                echo 'Running PHP lint...'
                script {
                    if (isUnix()) {
                        sh '''
                            php -v
                            find . -name "*.php" -not -path "./vendor/*" | xargs -n 1 php -l
                        '''
                    } else {
                        bat '''
                            php -v
                            for /f "delims=" %%f in ('dir /s /b *.php ^| findstr /v /i "vendor"') do php -l "%%f"
                        '''
                    }
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Composer dependencies'
                script {
                    if (isUnix()) {
                        sh 'composer install --no-dev --prefer-dist'
                    } else {
                        bat 'composer install --no-dev --prefer-dist'
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                script {
                    if (isUnix()) {
                        sh """
                            docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                        """
                    } else {
                        bat """
                            docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                        """
                    }
                }
            }
        }

        stage('Docker Integration Test') {
            steps {
                echo 'Running Docker Compose tests...'
                script {
                    if (isUnix()) {
                        sh '''
                            docker-compose up -d db
                            sleep 15

                            docker-compose run --rm app php -v
                            docker-compose run --rm app php -r "echo 'PHP Configuration OK';"

                            docker-compose down -v
                        '''
                    } else {
                        bat '''
                            docker-compose up -d db
                            timeout /t 15 /nobreak

                            docker-compose run --rm app php -v
                            docker-compose run --rm app php -r "echo PHP Configuration OK;"

                            docker-compose down -v
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning up Docker resources'
            script {
                if (isUnix()) {
                    sh 'docker system prune -f || true'
                } else {
                    bat 'docker system prune -f'
                }
            }
        }
        success {
            echo 'Jenkins CI SUCCESS — Azure will build Docker from GitHub'
        }
        failure {
            echo 'Jenkins CI FAILED — Fix code before pushing'
        }
    }
}