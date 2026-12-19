pipeline {
    agent none

    stages {
        stage('Three Node Parallel Execution') {
            parallel {
                stage('Controller') {
                    agent { label 'built-in' }
                    steps {
                        echo 'BUILD RUNNING ON CONTROLLER'
                        sh 'hostname'
                        sh 'whoami'
                    }
                }

                stage('Remote Agent 1') {
                    agent { label 'remote-agent' }
                    steps {
                        echo 'BUILD RUNNING ON REMOTE AGENT 1'
                        sh 'hostname'
                        sh 'whoami'
                    }
                }

                stage('Remote Agent 2') {
                    agent { label 'remote-agent-2' }
                    steps {
                        echo 'BUILD RUNNING ON REMOTE AGENT 2'
                        sh 'hostname'
                        sh 'whoami'
                    }
                }
            }
        }
    }
}
