 pipeline {
    agent any
    stages {
        stage('Build') {
            steps { echo 'Building...' }
        }
        stage('Deploy') {
            steps { 
                echo "Deploying to ${params.TARGET_ENV}..."
            }
        }
    }
}
