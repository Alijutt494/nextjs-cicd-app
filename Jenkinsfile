pipeline {
  agent any

  environment {
    VERCEL_TOKEN = credentials('vercel-token')
  }

  stages {
    stage('install') {
      steps {
        bat 'npm install'
      }
    }
    stage('test') {
      steps {
        echo 'test stage'
        bat 'npm test'
      }
    }
    stage('build') {
      steps {
        bat 'npm run build'
      }
    }

    stage('deploy') {
      steps {
        bat 'if exist .vercel rmdir /s /q .vercel'
        bat 'npx vercel deploy --prod --yes --confirm --token %VERCEL_TOKEN% --scope Ali-projects --project cicd-nodejs'
      }
    }
  }
}
