pipeline {
    agent any

    environment {
        IMAGE_NAME = "college-website"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Load Image to Minikube') {
            steps {
                sh '''
                    # Save image to tar
                    docker save ${IMAGE_NAME}:${IMAGE_TAG} -o /tmp/college-website.tar
                    
                    # Load into Minikube's Docker daemon
                    docker cp /tmp/college-website.tar minikube:/tmp/
                    docker exec minikube docker load -i /tmp/college-website.tar
                    
                    # Cleanup
                    rm /tmp/college-website.tar
                    docker exec minikube rm /tmp/college-website.tar
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    # Apply Kubernetes manifests
                    kubectl apply -f kubernetes/deployment.yaml
                    kubectl apply -f kubernetes/service.yaml
                    
                    # Wait for deployment
                    kubectl rollout status deployment/college-website-deployment --timeout=3m
                    
                    # Get status
                    echo "=== Deployment Status ==="
                    kubectl get deployments
                    echo ""
                    echo "=== Pods ==="
                    kubectl get pods
                    echo ""
                    echo "=== Service ==="
                    kubectl get service college-website-service
                    echo ""
                    echo "=== Access your website ==="
                    echo "Run on Windows: minikube service college-website-service --url"
                '''
            }
        }
    }
    
    post {
        success {
            echo '✅ Deployment successful!'
            echo 'Access website: minikube service college-website-service --url'
        }
        failure {
            echo '❌ Deployment failed. Check logs above.'
        }
    }
}
