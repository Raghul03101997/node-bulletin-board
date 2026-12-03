pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    app: devsecops-agent
spec:
  containers:
  - name: docker-cli
    image: docker:24.0.7-cli
    command:
    - cat
    tty: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  - name: trivy
    image: aquasec/trivy:0.48.3
    command:
    - cat
    tty: true
  - name: kubectl
    image: bitnami/kubectl:latest
    command:
    - cat
    tty: true
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
'''
        }
    }

    environment {
        DOCKER_USER   = credentials('docker-hub-credentials') // e.g. 'johndoe'
        IMAGE_NAME    = 'getting-started-app'
        IMAGE_TAG     = "${BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                echo "Source code automatically checked out by SCM runner!"
            }
        }

        stage('2. Build Docker Image') {
            steps {
                container('docker-cli') {
                    dir('bulletin-board-app') {
                        sh "docker build -t ${DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} ."
                    }
                }
            }
        }

        stage('3. Security Scan (Trivy)') {
            steps {
                container('trivy') {
                    sh "trivy image --severity HIGH,CRITICAL ${DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('4. Push to Docker Hub') {
            steps {
                container('docker-cli') {
                    withCredentials([usernamePassword(credentialsId: "${CRED_ID}", usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh "echo \$DOCKER_CREDS_PSW | docker login -u \$DOCKER_CREDS_USR --password-stdin"
                        sh "docker push ${DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}"
                        sh "docker tag ${DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} ${DOCKER_CREDS_USR}/${IMAGE_NAME}:latest"
                        sh "docker push ${DOCKER_CREDS_USR}/${IMAGE_NAME}:latest"
                    }
                }
            }
        }

        stage('5. Deploy to Kubernetes') {
            steps {
                container('kubectl') {
                    sh """
                        kubectl create deployment ${IMAGE_NAME} --image=${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG} -n jenkins --dry-run=client -o yaml | kubectl apply -f -
                        kubectl rollout status deployment/${IMAGE_NAME} -n jenkins --timeout=60s
                    """
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo "Successfully built, scanned, pushed, and deployed!"
        }
    }
}
