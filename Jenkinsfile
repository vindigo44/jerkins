pipeline {
    agent { docker { image 'python:3.14.0-alpine3.22' } }

    stage('Test') {
    ...
}

    stage('Agent Demo - Docker') {
        agent {
            docker { image 'python:3.14.0-alpine3.22' }
        }
        steps {
            echo "Stage exécuté avec un agent Docker dédié"
            sh 'python --version'
        }
    }

    stage('Deploy') {
        ...
    }
}
