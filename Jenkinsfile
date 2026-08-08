// Declarative Jenkins pipeline — functional equivalent of .github/workflows/ci.yml,
// for teams running self-hosted Jenkins (see ansible/roles/jenkins/) instead of
// GitHub Actions. Same stages: test -> quality gate -> build -> scan -> push -> notify.
pipeline {
    agent any

    environment {
        AWS_REGION    = 'ap-south-1'
        ECR_REGISTRY  = credentials('ecr-registry-url')
        SONAR_TOKEN   = credentials('sonar-token')
        SLACK_WEBHOOK = credentials('slack-webhook-url')
    }

    parameters {
        choice(name: 'TARGET_ENV', choices: ['dev', 'staging', 'prod'], description: 'Deploy target')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Unit Tests') {
            matrix {
                axes {
                    axis { name: 'SERVICE'; values 'backend', 'payment-service' }
                }
                stages {
                    stage('Test') {
                        steps {
                            dir("app/${SERVICE}") {
                                sh 'npm ci && npm test'
                            }
                        }
                    }
                }
            }
        }

        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('sonarqube-server') {
                    sh 'sonar-scanner -Dsonar.login=$SONAR_TOKEN'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build & Scan Images') {
            matrix {
                axes {
                    axis { name: 'SERVICE'; values 'frontend', 'backend', 'payment-service' }
                }
                stages {
                    stage('Docker Build') {
                        steps {
                            sh """
                                docker build -t $ECR_REGISTRY/ecommerce-${SERVICE}:${GIT_COMMIT} app/${SERVICE}
                            """
                        }
                    }
                    stage('Trivy Scan') {
                        steps {
                            sh """
                                trivy image --severity CRITICAL,HIGH --exit-code 1 \
                                    $ECR_REGISTRY/ecommerce-${SERVICE}:${GIT_COMMIT}
                            """
                        }
                    }
                    stage('Push to ECR') {
                        when { branch pattern: 'dev|staging|main', comparator: 'REGEXP' }
                        steps {
                            sh """
                                aws ecr get-login-password --region $AWS_REGION | \
                                    docker login --username AWS --password-stdin $ECR_REGISTRY
                                docker push $ECR_REGISTRY/ecommerce-${SERVICE}:${GIT_COMMIT}
                            """
                        }
                    }
                }
            }
        }

        stage('Update GitOps Repo') {
            when { branch pattern: 'dev|staging|main', comparator: 'REGEXP' }
            steps {
                sh """
                    sed -i "s|tag:.*|tag: ${GIT_COMMIT}|" helm/backend/values-${params.TARGET_ENV}.yaml
                    git config user.email 'ci-bot@ecommerce.local'
                    git config user.name 'ci-bot'
                    git commit -am 'ci: bump image tag ${GIT_COMMIT}' || true
                    git push origin HEAD:${BRANCH_NAME}
                """
            }
        }
    }

    post {
        always {
            script {
                def status = currentBuild.currentResult
                sh """
                    curl -X POST -H 'Content-type: application/json' \
                    --data '{"text":"Jenkins pipeline ${status} for ${BRANCH_NAME} (build #${BUILD_NUMBER})"}' \
                    $SLACK_WEBHOOK
                """
            }
        }
    }
}
