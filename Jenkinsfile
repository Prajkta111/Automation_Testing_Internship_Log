pipeline {

    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                bat 'node --version'
                bat 'npm --version'
                bat 'git --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('SauceDemo_POM_Pattern') {
                    bat 'npm ci'
                }
            }
        }

        stage('Install Playwright Browser') {
            steps {
                dir('SauceDemo_POM_Pattern') {
                    bat 'npx playwright install chromium firefox webkit'
                }

            }
        }

        stage('Execute Playwright Tests') {
            steps {
                dir('SauceDemo_POM_Pattern') {
                    bat 'npx playwright test'
                }
            }
        }

    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'SauceDemo_POM_Pattern/playwright-report/**, SauceDemo_POM_Pattern/test-results/**',
                allowEmptyArchive: true
            )
        }
    }
}