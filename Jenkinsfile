// Jenkinsfile - TP Jenkins Pipeline
// Pipeline déclaratif : Checkout -> Build -> Test -> Package -> Run
// Compatible Linux/macOS (sh) et Windows (bat).

def runCmd(String cmd) {
    if (isUnix()) {
        sh cmd
    } else {
        bat cmd
    }
}

pipeline {
    agent any

    // Noms à configurer dans : Administrer Jenkins > Tools
    tools {
        maven 'Maven3'
        jdk 'JDK17'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    environment {
        APP_NAME = 'tp-pipeline'
        APP_VERSION = '1.0.0'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code source depuis GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compilation du projet...'
                runCmd 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Exécution des tests unitaires...'
                runCmd 'mvn -B test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Création du fichier JAR...'
                runCmd 'mvn -B package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Run') {
            steps {
                echo "Exécution de l'application..."
                runCmd "java -jar target/${APP_NAME}-${APP_VERSION}.jar"
            }
        }
    }

    post {
        success {
            echo 'Pipeline terminé avec SUCCÈS.'
        }
        failure {
            echo 'Le pipeline a ÉCHOUÉ. Consultez les logs.'
        }
        always {
            echo "Fin du build #${env.BUILD_NUMBER}"
        }
    }
}
