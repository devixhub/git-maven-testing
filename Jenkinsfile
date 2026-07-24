pipeline {

    agent any

    tools {
        jdk "JAVA_HOME_MASTER"
        maven "M2_HOME_MASTER"
    }

    stages {

        stage('Git Clone') {
            steps {
                git 'https://github.com/devixhub/git-maven-testing.git'
                echo 'Git clone completed'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn compile'
                echo 'Compile completed'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
                echo 'Test completed'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
                echo 'Package completed'
            }
        }

    }
}
