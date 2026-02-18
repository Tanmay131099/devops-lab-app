pipeline {
  agent any

  triggers {
    // Every 5 minutes (learning). Change later.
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
        sh 'echo "Quick backend health test in Docker..."'
        sh '''
          docker rm -f backend-test >/dev/null 2>&1 || true
          docker run -d --name backend-test -p 3001:3000 backend:dev
          sleep 2
          curl -sS http://localhost:3001/health | grep ok
          docker rm -f backend-test
        '''
      }
    }

    stage('Deploy') {
      steps {
        sh 'echo "Loading images into kind..."'
        sh 'kind load docker-image backend:dev --name ${CLUSTER_NAME}'
        sh 'kind load docker-image frontend:dev --name ${CLUSTER_NAME}'

        sh 'echo "Deploying to Kubernetes..."'
        sh 'kubectl apply -f k8s/'

        sh 'echo "Waiting for rollouts..."'
        sh 'kubectl rollout status deployment/backend --timeout=120s'
        sh 'kubectl rollout status deployment/frontend --timeout=120s'
      }
    }

    stage('Smoke Test') {
      steps {
        sh 'echo "Smoke test from inside the cluster..."'
        sh '''
          kubectl run curl-test --rm -i --restart=Never \
            --image=curlimages/curl:8.5.0 \
            -- curl -sS http://backend:3000/health | head -n 5
        '''
      }
    }
  }
}
