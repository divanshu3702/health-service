pipeline {
agent any

```
environment {
    IMAGE_NAME = "health-service"
    IMAGE_TAG = "v1.0"
}

stages {

    stage('Checkout Code') {
        steps {
            git branch: 'main',
            credentialsId: 'github-token',
            url: 'https://github.com/divanshu3702/health-service.git'
        }
    }

    stage('Build Project') {
        steps {
            sh 'mvn clean package'
        }
    }

    stage('Run Unit Tests') {
        steps {
            sh 'mvn test'
        }
    }

    stage('Code Coverage') {
        steps {
            sh 'mvn jacoco:report'
        }
    }

    stage('Build Docker Image') {
        steps {
            sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
        }
    }

    stage('Deploy Container') {
        steps {
            sh '''
            docker rm -f health-service || true
            docker run -d -p 8080:8080 \
            --name health-service \
            --restart unless-stopped \
            $IMAGE_NAME:$IMAGE_TAG
            '''
        }
    }

}

post {
    success {
        echo "Deployment Successful 🚀"
    }
    failure {
        echo "Pipeline Failed ❌"
    }
}
```

}
