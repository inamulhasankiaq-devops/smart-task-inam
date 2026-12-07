pipeline {
agent any
environment {
   AWS_DEFAULT_REGION= 'ap-south-1'
}


stages {
  stage('git checkout') {
    steps {
      git branch: 'Inamul',
      url: 'https://github.com/inamulhasankiaq-devops/smart-task-inam.git'
    }
  }
  stage('SonarQube analysis') {
    environment {
      SCANNER_HOME = tool 'Sonar-scanner'
    }
    steps {
    withSonarQubeEnv('SonarQube') {
         sh '''$SCANNER_HOME/bin/sonar-scanner \
         -Dsonar.projectKey=sonarqube-project \
         -Dsonar.projectName=sonarqube-project \
         -Dsonar.sources=src/ \
         -Dsonar.java.binaries=target/classes/ \
         -Dsonar.exclusions=src/test/java/****/*.java \
         -Dsonar.java.libraries=/var/lib/jenkins/.m2/**/*.jar \
         -Dsonar.projectVersion=${BUILD_NUMBER}-${GIT_COMMIT_SHORT}'''
       }
     }
}
   stage('SQuality Gate') {
     steps {
       timeout(time: 1, unit: 'MINUTES') {
       waitForQualityGate abortPipeline: true
       }
  }
}
}
}
