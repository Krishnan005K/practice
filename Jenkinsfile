pipeline {
    agent any

    tools {
        jdk 'JDK 11'
    }

    stages {

        stage('Checkout') {
            steps {
                git url: 'https://github.com/Krishnan005K/practice.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                echo 'Just building manually'
            }
        }

        stage('Test') {
            steps {
                echo 'tests to run'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging manually'
            }
        }

    }
}
