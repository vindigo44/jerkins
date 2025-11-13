pipeline {
    agent { docker { image 'python:3.14.0-alpine3.22' } }

    stages {
        stage('Test Docker') {
            steps {
                sh 'python --version'
                sh 'echo Pipeline dans Docker OK'
            }
        }
    }
}
