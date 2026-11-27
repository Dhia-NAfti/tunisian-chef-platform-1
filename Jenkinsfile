
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {

        stage('1. Checkout SCM') {
            steps {
                echo 'Cloning Tunisian Chef Platform...'

                git branch: 'main',
                    url: 'https://github.com/Dhia-NAfti/tunisian-chef-platform-1.git'

                sh 'ls -la'
            }
        }

        stage('2. Validate Application') {
            steps {
                echo 'Validating project files...'

                sh '''
                    set -eu

                    test -f docker-compose.yml
                    test -s html/index.html

                    docker compose config > /dev/null

                    echo "SUCCESS: Application validation passed!"
                '''
            }
        }

        stage('3. Pull Docker Image') {
            steps {
                echo 'Pulling Nginx Alpine image...'

                sh '''
                    docker compose pull web
                '''
            }
        }

        stage('4. Deploy Application') {
            steps {
                echo 'Deploying Tunisian Chef Platform...'

                sh '''
                    docker compose up -d --remove-orphans
                '''
            }
        }

        stage('5. Verify Deployment') {
            steps {
                echo 'Checking application availability...'

                sh '''
                    set -eu

                    docker compose ps

                    for i in $(seq 1 15); do
                        if curl -fsS http://127.0.0.1:8081/ > /dev/null; then
                            echo "SUCCESS: Application is responding!"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "ERROR: Application health check failed!"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Tunisian Chef Platform deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}

