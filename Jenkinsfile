pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devops-demo-app'
        CONTAINER  = 'devops-demo-app'
    }

    // Poll GitHub every 2 minutes (or use a GitHub webhook instead)
    triggers { pollSCM('H/2 * * * *') }

    stages {
        stage('Checkout') {
            steps { checkout scm }   // Step 2: pull source from GitHub
        }
        stage('Test') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                pytest -q
                '''
            }
        }
        stage('Build Docker Image') {   // Step 4a
            steps { sh 'docker build -t $IMAGE_NAME:${BUILD_NUMBER} -t $IMAGE_NAME:latest .' }
        }
        stage('Run Container') {        // Step 4b
            steps {
                sh '''
                docker rm -f $CONTAINER || true
                docker run -d --name $CONTAINER -p 5000:5000 $IMAGE_NAME:latest
                sleep 3
                curl -f http://localhost:5000/health
                '''
            }
        }
    }
    post {
        success { echo 'App is running at http://<jenkins-host>:5000' }
        failure { echo 'Pipeline failed - check the console output.' }
    }
}
