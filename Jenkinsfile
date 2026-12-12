pipeline{
    agent any 
    environment{
        IMAGE_NAME = 'sairam600582/my-app'
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'eks-cluster'
    }
    stages{
        stage('workspace'){
            steps{
                cleanWs()
            }
        }
        stage('ContiDown'){
            steps{
                git branch: 'main', url: 'https://github.com/sairam-b0/py-doc-k8s-project-.git'
            }
        }
        stage('Install and Test') {
            agent {
                docker {
                    image 'python:3.12-alpine'
                    reuseNode true
                }
            }
            
            steps{
                sh '''
                    python -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/python -m compileall -q .
                '''
            }
        }
        stage('ContiBuild'){
            steps{
                script {
                    def appImage = docker.build("${IMAGE_NAME}:${BUILD_NUMBER}")
                    env.BUILT_IMAGE = "${IMAGE_NAME}:${BUILD_NUMBER}"
                }
            }
        }
        stage('push image'){
            steps{
                script{
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        'dockerhub-creds'
                    ) {
                        def appImage = docker.image(env.BUILT_IMAGE)
                        appImage.push()
                        appImage.push('latest')
                    }
                }
            }
        }
        stage('Deploy to eks'){
            steps{
                sh '''
                echo "Checking Kubernetes files..."
            ls -la k8s/

            echo "Connecting to EKS..."
            aws eks update-kubeconfig \
                --region ${AWS_REGION} \
                --name ${EKS_CLUSTER}

            echo "Checking deployment configuration..."
            grep -nE 'name:|namespace:|image:' k8s/deployment.yml

            echo "Deploying application..."
            sed "s|sairam600582/my-app:latest|${BUILT_IMAGE}|g" \
                k8s/deployment.yml | kubectl apply -n flask-app -f -

            echo "Deploying service..."
            kubectl apply -n flask-app -f k8s/svc-1.yml

            echo "Checking rollout..."
            kubectl rollout status deployment/python-app \
                -n flask-app --timeout=180s

            kubectl get pods -n flask-app
            kubectl get services -n flask-app
        '''
            }
        }
        }
}