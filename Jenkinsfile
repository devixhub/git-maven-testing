pipeline {

    agent (
        lebel 'linux_slave'
    )

    tools {
        jdk "JAVA_HOME_LINUX"
        maven "M2_HOME_LINUX"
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
