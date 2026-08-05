pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh 'chmod +x gradlew'
                sh './gradlew clean build -x test'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'orderping-api/build/libs/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'OrderPing 빌드 성공'
        }

        failure {
            echo 'OrderPing 빌드 실패'
        }
    }
}