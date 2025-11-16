// Jenkinsfile (Declarative Pipeline)

pipeline {
    // 1. Агент (Agent): Визначає, де буде виконуватися пайплайн.
    // 'any' означає, що він може виконуватися на будь-якому доступному вузлі Jenkins.
    agent any

    // 2. Середовище (Environment): Змінні, доступні для всіх стадій.
    environment {
        // Замініть 'java-app' на ваше ім'я образу
        DOCKER_IMAGE = 'java-app' 
    }

    // 3. Стадії (Stages): Серія кроків для виконання
    stages {
        stage('Checkout') {
            steps {
                // Крок для вивантаження коду з Git (виконується автоматично)
                echo 'Checking out source code...'
                // Додатковий крок для верифікації
                sh 'ls -l'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                // Приклад використання Maven для збірки JAR/WAR
                // sh 'mvn clean install -DskipTests'
                sh 'echo "App successfully compiled!"'
            }
        }
        stage('Test') {
            // Умовне виконання стадії
            when {
                // Виконується лише на гілці 'main' або 'master'
                branch 'main'
            }
            steps {
                echo "Running unit tests on the main branch..."
                // sh 'mvn test'
                sh 'echo "Tests passed!"'
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying to Staging Environment..."
                // Тут можуть бути команди для Docker або Kubernetes
                // sh 'docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .'
            }
        }
    }

    // 4. Пост-білд Дії (Post-build Actions)
    post {
        // Виконується завжди, незалежно від результату
        always {
            echo 'One more thing...'
        }
        // Виконується лише у разі успіху
        success {
            echo 'Pipeline finished successfully!'
            // Відправити сповіщення на Slack або Email
        }
        // Виконується лише у разі збою
        failure {
            echo 'Pipeline failed!'
        }
    }
}
