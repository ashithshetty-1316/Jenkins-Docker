pipeline {
    agent any

    environment {
        REGISTRY   = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON_EXE = "C:\\Users\\User\\AppData\\Local\\Python\\bin\\python.exe"
        DOCKER_EXE = "C:\\Users\\User\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat "\"%PYTHON_EXE%\" app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "\"%DOCKER_EXE%\" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat """
                if not exist "%WORKSPACE%\\.dockercfg" mkdir "%WORKSPACE%\\.dockercfg"
                echo {} > "%WORKSPACE%\\.dockercfg\\config.json"
                set "DOCKER_CONFIG=%WORKSPACE%\\.dockercfg"
                "%DOCKER_EXE%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
