pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "coffeeshop-site"
        AWS_BUCKET = "coffeeshop-frontend-prod"      // ✅ Your S3 bucket name
        AWS_REGION = "us-east-1"
        CLOUDFRONT_DISTRIBUTION_ID = "E123456ABCDEFG" // ✅ Your CloudFront ID
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'shop', url: 'https://github.com/AnnaReddybandi/coffeeshop.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image ${DOCKER_IMAGE}"
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }

        stage('Extract Build Files') {
            steps {
                echo "Extracting build files from Docker image"
                sh '''
                docker create --name temp_container ${DOCKER_IMAGE}
                docker cp temp_container:/usr/share/nginx/html ./build || docker cp temp_container:/build ./build
                docker rm temp_container
                '''
            }
        }

        stage('Upload to S3') {
            steps {
                echo "Uploading files to S3 bucket: ${AWS_BUCKET}"
                sh '''
                aws s3 sync build/ s3://${AWS_BUCKET} --delete --region ${AWS_REGION}
                '''
            }
        }

        stage('Invalidate CloudFront Cache') {
            steps {
                echo "Invalidating CloudFront Cache"
                sh '''
                aws cloudfront create-invalidation \
                  --distribution-id ${CLOUDFRONT_DISTRIBUTION_ID} \
                  --paths "/*"
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Deployment Successful!"
            echo "✅ Production URL:"
            echo "👉 https://<YOUR_CLOUDFRONT_DOMAIN>"
        }
        failure {
            echo "❌ Pipeline Failed!"
        }
    }
}
