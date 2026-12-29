pipeline {
  agent any

  options {
    // The Checkout stage below does it, so the commit hash can be recorded
    skipDefaultCheckout()
  }

  triggers {
    // Triggered instantly by the GitHub webhook on push to main
    githubPush()
  }

  environment {
    // Mail settings for the contact API. Kept on the server, not in git.
    MAIL_ENV_FILE = '/workspace/jxtechstudio/.env'
  }

  // Every docker compose command needs "-p jxtechstudio": without it the project
  // is named after the Jenkins workspace, which would start a second set of
  // containers and an empty contact-data volume.
  stages {
    stage('Checkout') {
      steps {
        script {
          env.DEPLOY_COMMIT = checkout(scm).GIT_COMMIT
          if (fileExists(env.MAIL_ENV_FILE)) {
            env.ENV_FILE_ARGS = "--env-file ${env.MAIL_ENV_FILE}"
          } else {
            env.ENV_FILE_ARGS = ''
            echo "⚠️ ${env.MAIL_ENV_FILE} not found: contact requests will be saved but not emailed."
          }
        }
      }
    }

    // The current site keeps running until the new images are ready
    stage('Build Docker Image') {
      steps {
        sh '''
          echo "🔨 Building images from commit $DEPLOY_COMMIT..."
          docker compose -p jxtechstudio $ENV_FILE_ARGS build --no-cache
        '''
      }
    }

    stage('Deploy Container') {
      steps {
        sh '''
          echo "🚀 Deploying containers..."
          docker compose -p jxtechstudio $ENV_FILE_ARGS up -d --remove-orphans
        '''
      }
    }

    stage('Check Site') {
      steps {
        retry(5) {
          sh '''
            sleep 3
            docker compose -p jxtechstudio $ENV_FILE_ARGS exec -T web wget -q -T 5 -O /dev/null http://127.0.0.1/
          '''
        }
        echo "Deployed commit: ${env.DEPLOY_COMMIT}"
      }
    }
  }

  post {
    success {
      echo '✅ Deployment successful!'
    }
    failure {
      echo '❌ Build failed! Check Jenkins logs.'
    }
  }
}
