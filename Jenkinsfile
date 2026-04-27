pipeline {
  agent any

  environment {
    APP_NAME = "hello-jenkins"
    REGISTRY = "docker.io/sit28"
    IMAGE_TAG = "${BUILD_NUMBER}"
    IMAGE = "${REGISTRY}/${APP_NAME}:${IMAGE_TAG}"
    KUBE_NAMESPACE = "default"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t ${IMAGE} .'
      }
    }

    stage('Push Docker Image') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'dockerhub-creds',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push ${IMAGE}
            docker tag ${IMAGE} ${REGISTRY}/${APP_NAME}:latest
            docker push ${REGISTRY}/${APP_NAME}:latest
            docker logout
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG_FILE')]) {
          sh '''
            export KUBECONFIG=$KUBECONFIG_FILE
            kubectl -n ${KUBE_NAMESPACE} apply -f k8s/
            kubectl -n ${KUBE_NAMESPACE} set image deployment/${APP_NAME} ${APP_NAME}=${IMAGE}
            kubectl -n ${KUBE_NAMESPACE} rollout status deployment/${APP_NAME}
          '''
        }
      }
    }
  }

  post {
    always {
      sh 'docker image prune -f || true'
    }
  }
}
