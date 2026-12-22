
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven-3.9.9'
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
                            mvn -B -s "$MAVEN_SETTINGS" sonar:sonar \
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
    }

    post {
        always {
            junit testResults: '**/target/surefire-reports/*.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: '**/target/*.war',
                             allowEmptyArchive: true
        }
    }
}
