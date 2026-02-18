pipeline {
    agent any
    environment {
        SONAR_HOME = tool 'sonar-integration'
    }

    stages {
        stage("cloning the code"){
            steps{
                git url: "https://github.com/LondheShubham153/wanderlust.git", branch: "dev"
            }
        }
        stage('Sonar Quality Analysis') {
            steps {
                withSonarQubeEnv('sonar-integration') {
                    sh '''
                      $SONAR_HOME/bin/sonar-scanner \
                      -Dsonar.projectName=wanderlust \
                      -Dsonar.projectKey=wanderlust
                    '''
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                dependencyCheck additionalArguments: '--scan .', odcInstallation: 'dc'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
       stage("deploy"){
           steps{
               sh "docker-compose up -d"
                  
            }
        }
    }
}
