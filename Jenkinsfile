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
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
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
        // Automatically creates env.DOCKER_CREDS_USR and env.DOCKER_CREDS_PSW
        DOCKER_CREDS = credentials('docker-hub-credentials')
        IMAGE_NAME   = 'getting-started-app'
        IMAGE_TAG    = "${BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                echo "Source code checked out by SCM runner!"
            }
        }

        stage('2. Build Docker Image') {
            steps {
                container('docker-cli') {
                    dir('bulletin-board-app') {
                        // Use env.DOCKER_CREDS_USR to read from environment variables
                        sh "docker build -t ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} ."
                    }
                }
            }
        }

        stage('3. Security Scan (Trivy)') {
            steps {
                container('trivy') {
                    sh "trivy image --severity HIGH,CRITICAL ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}"
                }
            }
        }

        stage('4. Push to Docker Hub') {
            steps {
                container('docker-cli') {
                    sh "echo \$DOCKER_CREDS_PSW | docker login -u \$DOCKER_CREDS_USR --password-stdin"
                    sh "docker push ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker tag ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:latest"
                    sh "docker push ${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:latest"
                }
            }
        }

        stage('5. Deploy to Kubernetes') {
            steps {
                container('kubectl') {
                    sh """
                        echo "--- 1. Generating Deployment Manifest ---"
                        kubectl create deployment ${IMAGE_NAME} --image=${env.DOCKER_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} --dry-run=client -o yaml > deploy.yaml
                        
                        echo "--- 2. Manifest Preview ---"
                        cat deploy.yaml
                        
                        echo "--- 3. Applying Manifest to 'jenkins' Namespace ---"
                        kubectl apply -f deploy.yaml -n jenkins
                        
                        echo "--- 4. Checking Created Resources ---"
                        kubectl get deployments -n jenkins
                        kubectl get pods -n jenkins
                        
                        echo "--- 5. Waiting for Rollout ---"
                        kubectl rollout status deployment/${IMAGE_NAME} -n jenkins --timeout=60s
                    """
                }
            }
        }
    }

    post {
        always {
            // Built-in Jenkins step; no extra plugin required
            deleteDir()
        }
        success {
            echo "Pipeline completed successfully!"
        }
    }
}
