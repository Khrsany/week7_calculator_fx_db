pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/khrsany/sum-product_fx.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t calculator-app .'
            }
        }

        stage('Run Docker') {
            steps {
                sh 'docker compose up -d'
            }
        }
    }
}