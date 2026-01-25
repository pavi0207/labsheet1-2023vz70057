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
                bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pytest'
            }
        }

        stage('Package') {
            steps {
                bat '''
                "C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pip install --upgrade setuptools wheel
                "C:\\Users\\HP\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" setup.py bdist_wheel
                '''
            }
        }
    }
}
