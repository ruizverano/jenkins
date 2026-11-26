// Actividad 3 — Laboratorio: desarrollo de pipeline de Jenkins
// Asignatura: Entornos de Integración y Entrega Continua (MUDEVOPS)
//
// Cómo usarlo en Jenkins (caso práctico 2):
//   1. New Item → Pipeline
//   2. Definition: "Pipeline script"
//   3. Pegar este archivo completo en el cuadro Script
//   4. Guardar y Build Now
//
// Agente: etiqueta "docker" (la del agent01 en unir-build-tools).
// Repo de la app bajo prueba: jafraileni/unir-cicd (primer caso práctico).

pipeline {
    agent {
        label 'docker'
    }

    stages {
        stage('Source') {
            steps {
                git 'https://github.com/jafraileni/unir-cicd.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building stage!'
                sh 'make build'
            }
        }

        stage('Unit tests') {
            steps {
                sh 'make test-unit'
                archiveArtifacts artifacts: 'results/*.xml'
            }
        }

        // NUEVO respecto al Jenkinsfile base: pruebas de API
        stage('API tests') {
            steps {
                sh 'make test-api'
                archiveArtifacts artifacts: 'results/*.xml'
            }
        }

        // NUEVO: pruebas end-to-end (Cypress)
        stage('E2E tests') {
            steps {
                sh 'make test-e2e'
                archiveArtifacts artifacts: 'results/*.xml'
            }
        }
    }

    post {
        always {
            // Publica los informes JUnit (unit, api y cypress) en la UI de Jenkins
            junit 'results/*_result.xml'
            cleanWs()
        }

        // Correo SOLO si el pipeline falla (criterio 2 de la rúbrica)
        failure {
            echo "El trabajo ${env.JOB_NAME} ha fallado en la ejecución número ${env.BUILD_NUMBER}."

            // No hace falta configurar SMTP para la entrega: deja el echo de arriba
            // como evidencia y, si quieres probar el paso real, descomenta UNA opción.

            // Opción A — paso mail (plugin Mailer)
            // mail(
            //     to: 'tu-correo@ejemplo.com',
            //     subject: "Fallo en ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //     body: "El trabajo ${env.JOB_NAME} ha fallado en la ejecución número ${env.BUILD_NUMBER}."
            // )

            // Opción B — Email Extension Plugin (Snippet Generator → emailext)
            // emailext(
            //     to: 'tu-correo@ejemplo.com',
            //     subject: "Fallo en ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //     body: "El trabajo ${env.JOB_NAME} ha fallado en la ejecución número ${env.BUILD_NUMBER}."
            // )
        }
    }
}
