pipeline {
  agent any
environment {
    VERCEL_TOKEN = credentials('vercel-token')
  }
  stages {
    stage('install') {
      steps {
        // your actual steps here, e.g.:
        bat 'npm install'
      }
    }

    stage('build') {
      steps {
        bat 'npm run build'
      }
    }
 stage('deploy') {
  steps {
    // Remove any broken or outdated Vercel config
    bat 'if exist .vercel rmdir /s /q .vercel'

    // Deploy to Vercel
    bat 'npx vercel --prod --yes --token = %VERCEL_TOKEN%'
  }
}
  }
}
