pipeline {

    // Agent global pour le pipeline
    agent {
        docker { image 'python:3.14.0-alpine3.22' }
    }

    stages {

        /* ---- Stage Test ---- */
        stage('Test') {
            steps {
                echo "Running tests…"
                sh "echo Simulated test OK"
            }
        }

        /* ---- Stage Agent Demo (Étape 4 du TP) ---- */
        stage('Agent Demo - Docker') {
            agent {
                docker { image 'python:3.14.0-alpine3.22' }
            }
            steps {
                echo "Stage exécuté avec un agent Docker dédié"
                sh "python --version"
            }
        }

        /* ---- Stage Deploy ---- */
        stage('Deploy') {
            steps {
                echo "Deploying…"
                sh "echo Deploy finished"
            }
        }

        /* ---- Stage Environment Variables (Étape 5 du TP) ---- */
        stage('Environment Demo') {
            environment {
                APP_NAME = "DemoJenkins"
                STAGE_OWNER = "THUSHAN"
            }
            steps {
                echo "Application : ${APP_NAME}"
                echo "Owner : ${STAGE_OWNER}"
                sh "echo Running environment demo for ${APP_NAME} by ${STAGE_OWNER}"
            }
        }

        /* ---- Stage Generate Test Report (Étape 6 du TP) ---- */
        stage('Generate Test Report') {
            steps {
                echo "Génération du rapport de test…"

                // Génération d’un fichier de rapport
                sh '''
                    echo "All tests passed successfully" > test-report.txt
                    echo "Generated on: $(date)" >> test-report.txt
                '''

                // Archivage du fichier comme artifact
                archiveArtifacts artifacts: 'test-report.txt', fingerprint: true
            }
        }

    } // fin stages

} // fin pipeline
