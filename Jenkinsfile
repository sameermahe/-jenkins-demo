 pipeline {
    agent any
    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t my-demo-image:${BUILD_NUMBER} .'
            }
        }
        stage('Run Image') {
            steps {
                sh 'docker run --rm my-demo-image:${BUILD_NUMBER}'
            }
        }
    }
}
