pipeline {
    agent {
        label 'warehouse-linux'
    }
    options {
        skipDefaultCheckout(true)
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }
        stage('Test') {
            steps {
                sh '''
                    mkdir -p reports
                    .venv/bin/python -m pytest -v --junitxml=reports/junit.xml
                '''
            }
            post {
                always {
                    junit 'reports/junit.xml'
                }
            }
        }
        stage('Package') {
            steps {
                sh '''
                    tar -czf warehouse-status-${BUILD_NUMBER}.tar.gz app.py requirements.txt
                '''
                archiveArtifacts artifacts: "warehouse-status-${BUILD_NUMBER}.tar.gz", fingerprint: true
            }
        }
    }
}
