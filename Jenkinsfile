
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn -B clean verify'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
                    withSonarQubeEnv('SonarQube-Local') {
                        bat 'mvn -B sonar:sonar -Dsonar.projectKey=SECOND_IA'
                    }
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        docker build --tag "%DOCKER_USER%/second_ia:latest" --tag "%DOCKER_USER%/second_ia:%BUILD_NUMBER%" .
                    '''
                }
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | docker login --username "%DOCKER_USER%" --password-stdin
                        if errorlevel 1 exit /b 1
                        docker push "%DOCKER_USER%/second_ia:%BUILD_NUMBER%"
                        if errorlevel 1 goto cleanup_fail
                        docker push "%DOCKER_USER%/second_ia:latest"
                        if errorlevel 1 goto cleanup_fail
                        docker logout
                        if errorlevel 1 exit /b 1
                        exit /b 0
                        :cleanup_fail
                        docker logout
                        exit /b 1
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SECOND_IA passed build, tests, SonarQube analysis, and Docker Hub publishing.'
        }
        failure {
            echo 'SECOND_IA pipeline failed. Check Console Output.'
        }
    }
}
