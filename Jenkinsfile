
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven-3.9.9'
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '866409326843'
        ECR_REPOSITORY = 'ecommerce-app'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: '974908b5-a337-4798-a2ba-5be34f1a00f5',
                        variable: 'MAVEN_SETTINGS'
                    )
                ]) {
                    sh 'mvn -B -s "$MAVEN_SETTINGS" clean verify'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: '974908b5-a337-4798-a2ba-5be34f1a00f5',
                        variable: 'MAVEN_SETTINGS'
                    )
                ]) {
                    withSonarQubeEnv('sonar-server') {
                        sh '''
                            mvn -B -s "$MAVEN_SETTINGS" \
                            org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                            -Dsonar.projectKey=EcommerceApp
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: '974908b5-a337-4798-a2ba-5be34f1a00f5',
                        variable: 'MAVEN_SETTINGS'
                    )
                ]) {
                    sh 'mvn -B -s "$MAVEN_SETTINGS" deploy -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY"
                    docker build -t "$IMAGE_URI:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY"

                    trivy --config /dev/null image \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    --format table \
                    --output trivy-image-report.txt \
                    "$IMAGE_URI:$BUILD_NUMBER"
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    #!/bin/bash
                    set -euo pipefail

                    IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY"

                    aws ecr get-login-password --region "$AWS_REGION" | \
                    docker login --username AWS --password-stdin \
                    "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

                    docker push "$IMAGE_URI:$BUILD_NUMBER"
                '''
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                    IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY"

                    kubectl set image deployment/ecommerce-app \
                    ecommerce-app="$IMAGE_URI:$BUILD_NUMBER"

                    kubectl rollout status deployment/ecommerce-app \
                    --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            junit testResults: '**/target/surefire-reports/*.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: '**/target/*.war',
                             allowEmptyArchive: true

            archiveArtifacts artifacts: 'trivy-image-report.txt',
                             allowEmptyArchive: true
        }

        success {
            emailext(
                to: 'shaikfarooq1718@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Ecommerce CI/CD pipeline completed successfully.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Status: SUCCESS

Build URL: ${env.BUILD_URL}

Regards,
Jenkins
                """
            )
        }

        failure {
            emailext(
                to: 'shaikfarooq1718@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Hello,

Your Ecommerce CI/CD pipeline has failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Status: FAILURE

Check the console output:
${env.BUILD_URL}console

Regards,
Jenkins
                """
            )
        }
    }
}
