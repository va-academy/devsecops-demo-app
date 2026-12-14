pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        IMAGE_NAME = 'vaacademy/devsecops-demo-app'
        K8S_NAMESPACE = 'devsecops'
        K8S_DEPLOYMENT = 'devsecops-demo-app'
        K8S_CONTAINER = 'devsecops-demo-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Gitleaks Secret Gate') {
            steps {
                sh 'gitleaks git -v --redact --exit-code 1 .'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv venv'
                sh 'venv/bin/pip install -r requirements.txt'
            }
        }

        stage('Test Application') {
            steps {
                sh 'venv/bin/python -m unittest test_app.py'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Snyk Dependency Gate') {
            steps {
                snykSecurity(
                    snykInstallation: 'Snyk',
                    snykTokenId: 'snyk-token',
                    targetFile: 'requirements.txt',
                    additionalArguments: '--command=venv/bin/python',
                    severity: 'high',
                    failOnIssues: true,
                    failOnError: true,
                    monitorProjectOnBuild: false
                )
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build --pull -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Verify Non-Root Container') {
            steps {
                sh '''
                    CONTAINER_UID=$(docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} id -u)
                    test "$CONTAINER_UID" -gt 0
                '''
            }
        }

        stage('Trivy Image Gate') {
            steps {
                sh 'trivy image --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh 'echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin'

                    script {
                        try {
                            sh 'docker push ${IMAGE_NAME}:${BUILD_NUMBER}'
                        } finally {
                            sh 'docker logout'
                        }
                    }
                }
            }
        }

        stage('Pull Published Image') {
            steps {
                sh 'docker image rm ${IMAGE_NAME}:${BUILD_NUMBER}'
                sh 'docker pull ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Prepare Kubernetes Manifest') {
            steps {
                sh '''
                    kubectl set image \
                      -f kubernetes/deployment.yaml \
                      ${K8S_CONTAINER}=${IMAGE_NAME}:${BUILD_NUMBER} \
                      --local -o yaml > deployment-release.yaml
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubernetes-kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        kubectl apply -f deployment-release.yaml

                        kubectl apply -f kubernetes/service.yaml

                        kubectl rollout status deployment/${K8S_DEPLOYMENT} \
                          -n ${K8S_NAMESPACE} \
                          --timeout=300s
                    '''
                }
            }
        }

        stage('Verify Kubernetes Deployment') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubernetes-kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        kubectl get deployments -n ${K8S_NAMESPACE}
                        kubectl get pods -n ${K8S_NAMESPACE}
                        kubectl get svc -n ${K8S_NAMESPACE}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'DevSecOps pipeline completed successfully.'
            echo 'Security-approved application deployed to Kubernetes.'
        }

        failure {
            echo 'Pipeline failed. Review the failed stage.'
        }

        always {
            deleteDir()
        }
    }
}
