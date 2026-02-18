pipeline {
  agent any

  triggers {
    // Runs automatically every 5 minutes (for learning).
    // You can change this later.
    cron('H/5 * * * *')
  }

  environment {
    CLUSTER_NAME = 'devops-lab'
  }

  stages {

    stage('Build') {
      steps {
        sh 'echo "Building Docker images..."'
        sh 'docker build -t backend:dev ./backend'
        sh 'docker build -t frontend:dev ./frontend'
      }
    }

    stage('Test') {
      steps {
        sh 'echo "Quick backend health test using Docker network..."'
        sh '''
          set -e

          # Create a temporary network (ignore error if it already exists)
          docker network create ci-net >/dev/null 2>&1 || true

          # Start backend container on that network
          docker rm -f backend-test >/dev/null 2>&1 || true
          docker run -d --name backend-test --network ci-net backend:dev

          # Give it a moment to start
          sleep 2

          # Run a curl container on the same network and call backend-test by name
          docker run --rm --network ci-net curlimages/curl:8.5.0 \
            curl -sS http://backend-test:3000/health | grep ok

          # Cleanup
          docker rm -f backend-test >/dev/null 2>&1 || true
          docker network rm ci-net >/dev/null 2>&1 || true
        '''
      }
    }

    stage('Deploy') {
      steps {
        sh 'echo "Loading images into kind cluster..."'
        sh 'kind load docker-image backend:dev --name ${CLUSTER_NAME}'
        sh 'kind load docker-image frontend:dev --name ${CLUSTER_NAME}'

        sh 'echo "Applying Kubernetes manifests..."'
        sh 'kubectl apply -f k8s/'

        sh 'echo "Waiting for rollouts..."'
        sh 'kubectl rollout status deployment/postgres --timeout=180s || true'
        sh 'kubectl rollout status deployment/backend --timeout=180s'
        sh 'kubectl rollout status deployment/frontend --timeout=180s'
      }
    }

    stage('Smoke Test') {
      steps {
        sh 'echo "Smoke testing backend from inside the cluster..."'
        sh '''
          set -e
          kubectl run curl-test --rm -i --restart=Never \
            --image=curlimages/curl:8.5.0 \
            -- curl -sS http://backend:3000/health | head -n 20
        '''
      }
    }
  }

  post {
    always {
      sh 'echo "Pipeline finished (success or failure)."'
    }
  }
}
