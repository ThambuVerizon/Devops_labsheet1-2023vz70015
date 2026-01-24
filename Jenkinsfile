pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Test') {
            steps {
                // Installs pytest and runs your test_calculator.py
                bat 'pip install pytest'
                bat 'pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                // Creates the calculator-1.0.0.whl file
                bat 'pip install wheel'
                bat 'pip install setuptools wheel'
                bat 'python setup.py bdist_wheel'
            }
        }
    }
}