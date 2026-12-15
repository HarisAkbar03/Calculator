pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }
    
    stages {
        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh '.venv/bin/python -m pytest'
            }
        }
        stage('SonarQube Analysis') {
            steps {
                script {
                        def scannerHome = tool 'SonarScanner'

                        withSonarQubeEnv('SonarQube') {
                            sh "${scannerHome}/bin/sonar-scanner -Dsonar.qualitygate.wait=true"
                        }
                }
            }
        }
        stage('Build') {
            steps {
                sh 'mkdir -p dist'
                sh 'tar -czf dist/calculator.tar.gz app.py'
            }
        }

        stage('Deploy') {
            steps {
                sh 'mkdir -p /var/jenkins_home/deployment'
                sh 'tar -xzf dist/calculator.tar.gz -C /var/jenkins_home/deployment'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'python3 /var/jenkins_home/deployment/app.py'
            }
        }
    }

    post {
        success {
            echo 'Pipeline successful!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}