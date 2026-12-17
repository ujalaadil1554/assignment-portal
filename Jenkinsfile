
pipeline {
    agent {
        label 'fa23-bai-045-linux'
    }

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
               sh 'echo "Using local project files"; ls -la'
            }
        }

        stage('Environment Check') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Agent Name: ${env.NODE_NAME}"
                sh 'hostname'
                sh 'pwd'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                script {
                    def result = sh(
                        script: '.venv/bin/python -m pytest -v --junitxml=pytest-results.xml',
                        returnStatus: true
                    )
                    env.TEST_STATUS = result.toString()
                    echo "Pytest exit code: ${env.TEST_STATUS}"
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    .venv/bin/python -c "import ci_report, json; from pathlib import Path; Path('testreport.json').write_text(json.dumps(ci_report.create_report(), indent=4))"
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'pytest-results.xml,testreport.json',
                    allowEmptyArchive: false
                )
            }
        }

        stage('Send Report') {
            steps {
                withCredentials([
                    string(credentialsId: 'report-token', variable: 'REPORT_TOKEN')
                ]) {
                    sh '.venv/bin/python ci_report.py'
                }

                script {
                    if (env.TEST_STATUS != '0') {
                        error('Automated tests failed. Marking build as FAILED.')
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Test exit code: ${env.TEST_STATUS}"
        }
        success {
            echo 'All tests passed!'
        }
        failure {
            echo 'Build failed. Check archived reports.'
        }
    }
}
