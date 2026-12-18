// Required Jenkins Credentials (Manage Jenkins -> Credentials -> Global):
// 1. docker-registry-creds  (Username with password) -> Docker Hub / Registry login
// 2. k3s-kubeconfig        (Secret file)            -> K3s cluster kubeconfig
// 3. remindercal-env       (Secret file)            -> Production .env file for K8s secrets

pipeline {
    agent any

    parameters {
        string(name: 'REGISTRY', defaultValue: 'docker.io/varutik332', description: 'Registry path (must be lowercase, e.g. docker.io/username)')
        booleanParam(name: 'DEPLOY_MONITORING', defaultValue: true, description: 'Deploy Prometheus & Grafana stack')
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        K8S_NAMESPACE  = 'remindercal'
        IMAGE_TAG      = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        REGISTRY_CLEAN = "${params.REGISTRY.toLowerCase()}"
        BACKEND_IMAGE  = "${REGISTRY_CLEAN}/remindercal-backend:${IMAGE_TAG}"
        FRONTEND_IMAGE = "${REGISTRY_CLEAN}/remindercal-frontend:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t "$BACKEND_IMAGE" ./backend
                    docker build -t "$FRONTEND_IMAGE" -f nginx/Dockerfile .
                '''
            }
        }

        stage('Smoke Test Application') {
            steps {
                // 1. Backend: Run tests directly inside the already-built image (no extra pip install needed)
                sh '''
                    docker run --rm \
                        -e SCHEDULER_ENABLED=false \
                        -e SECRET_KEY=ci-test-key \
                        "$BACKEND_IMAGE" sh -ec '
                            python -m compileall -q app alembic
                            python -c "from app.main import app; print(\\"FastAPI App Loaded:\\", app.title)"
                            [ "$(alembic heads | grep -c "(head)")" -eq 1 ]
                        '
                '''
                // 2. Frontend: Check JS syntax
                sh '''
                    docker run --rm -v "$WORKSPACE/frontend:/src:ro" node:20-alpine sh -ec '
                        for f in /src/sw.js /src/js/*.js; do node --check "$f"; done
                    '
                '''
            }
        }

        stage('Push Docker Images') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-registry-creds', usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
                        docker push "$BACKEND_IMAGE"
                        docker push "$FRONTEND_IMAGE"
                    '''
                }
            }
            post {
                always { sh 'docker logout || true' }
            }
        }

        stage('Deploy to K3s'){

        } 


            post {
                failure {
                    
                }
                success {
                    echo "Deployment successful! Access your app at: http://<your-k3s-node-ip>/"
                }
            }
        }
    }
}