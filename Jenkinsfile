pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Stage 1 - Descarga del codigo fuente') {
            steps {
                checkout scm
            }
        }

        stage('Stage 2 - Compilacion del proyecto') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Stage 3 - Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Stage 4 - Package') {
            steps {
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado correctamente'
        }
        failure {
            echo 'El pipeline fallo, revisar la consola'
        }
    }
}
