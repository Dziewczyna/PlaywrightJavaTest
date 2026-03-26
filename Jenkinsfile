pipeline {
    agent any
    tools {
        jdk 'JDK-21'
        maven 'Apache Maven 3.8.7'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Dziewczyna/PlaywrightJavaTest.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }
      stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
