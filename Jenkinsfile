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
        bat 'npx vercel --prod --token $VERCEL_TOKEN'
      }
    }
  }
}
