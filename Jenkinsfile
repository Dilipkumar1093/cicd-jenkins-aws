pipeline {
    agent any

    environment {
        AWS_REGION       = 'us-east-1'
        ECR_REGISTRY     = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        ECR_REPO         = 'myapp'
        IMAGE_TAG        = "${env.BUILD_NUMBER}"
        ECS_CLUSTER      = 'myapp-cluster'
        ECS_SERVICE      = 'myapp-service'
        TASK_DEFINITION  = 'myapp-task'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '🔄 Checking out source code...'
                checkout scm
            }
        }

        stage('Run Tests') {
            steps {
                echo '✅ Running unit tests...'
                sh '''
                    pip install -r requirements.txt
                    pytest tests/ --junitxml=test-results.xml --cov=app --cov-report=xml
                '''
            }
            post {
                always {
                    junit 'test-results.xml'
                }
            }
        }

        stage('Static Code Analysis') {
            steps {
                echo '🔍 Running static analysis...'
                sh '''
                    pip install flake8 bandit
                    flake8 app/ --max-line-length=120 --exclude=migrations
                    bandit -r app/ -ll
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                sh '''
                    docker build \
                        --build-arg BUILD_NUMBER=${BUILD_NUMBER} \
                        --build-arg GIT_COMMIT=${GIT_COMMIT} \
                        -t ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG} \
                        -t ${ECR_REGISTRY}/${ECR_REPO}:latest \
                        .
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                echo '📦 Pushing image to Amazon ECR...'
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} | \
                            docker login --username AWS --password-stdin ${ECR_REGISTRY}

                        docker push ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}
                        docker push ${ECR_REGISTRY}/${ECR_REPO}:latest
                    '''
                }
            }
        }

        stage('Deploy to ECS') {
            steps {
                echo '🚀 Deploying to AWS ECS (Blue/Green)...'
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    sh '''
                        # Register new task definition with updated image
                        TASK_DEF=$(aws ecs describe-task-definition \
                            --task-definition ${TASK_DEFINITION} \
                            --query "taskDefinition" --output json)

                        NEW_TASK_DEF=$(echo $TASK_DEF | python3 scripts/update_task_def.py \
                            --image ${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG})

                        NEW_TASK_ARN=$(aws ecs register-task-definition \
                            --cli-input-json "$NEW_TASK_DEF" \
                            --query "taskDefinition.taskDefinitionArn" \
                            --output text)

                        # Update ECS service with new task definition
                        aws ecs update-service \
                            --cluster ${ECS_CLUSTER} \
                            --service ${ECS_SERVICE} \
                            --task-definition $NEW_TASK_ARN \
                            --force-new-deployment

                        # Wait for deployment to complete
                        aws ecs wait services-stable \
                            --cluster ${ECS_CLUSTER} \
                            --services ${ECS_SERVICE}

                        echo "✅ Deployment successful! Running task: $NEW_TASK_ARN"
                    '''
                }
            }
        }

        stage('Health Check') {
            steps {
                echo '🏥 Running post-deployment health check...'
                sh '''
                    sleep 30
                    HEALTH=$(curl -s -o /dev/null -w "%{http_code}" \
                        http://${ALB_DNS}/health)
                    if [ "$HEALTH" != "200" ]; then
                        echo "❌ Health check failed with status: $HEALTH"
                        exit 1
                    fi
                    echo "✅ Health check passed!"
                '''
            }
        }
    }

    post {
        success {
            echo "🎉 Pipeline completed successfully! Build #${BUILD_NUMBER} deployed."
            slackSend(
                color: 'good',
                message: "✅ *Build #${BUILD_NUMBER} deployed successfully!*\nRepo: ${env.GIT_URL}\nBranch: ${env.BRANCH_NAME}"
            )
        }
        failure {
            echo "💥 Pipeline failed! Check logs for details."
            slackSend(
                color: 'danger',
                message: "❌ *Build #${BUILD_NUMBER} FAILED!*\nRepo: ${env.GIT_URL}\nBranch: ${env.BRANCH_NAME}"
            )
        }
        always {
            cleanWs()
        }
    }
}
