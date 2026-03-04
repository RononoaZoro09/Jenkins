pipeline {
    agent any
    options{
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20,unit:'MINUTES')
        retry(2)
    }
    environment {
        REPO_URL = 'https://github.com/malkiAbdelhamid/book-app.git'
        BRANCH  = 'master'
        IMAGE_NAME= 'book-application'
        CONTAINER_NAME = 'book-app-container'
        EXTERNAL_PORT = '3000'
    }
    stages {
        stage("cloning") {
            steps {
                git branch: "${BRANCH}",url: "${REPO_URL}"
            }
        }
        stage("installing") {
            steps {
                sh "npm install"
            }
        }
        stage("testing") {
            steps {
                sh "npm test"
            }
            post {
                always {
                    echo "Testing complete"
                }
            }
        }
        stage("build Docker Image") {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }
        stage("approval") {
            steps {
                input message: "do you want to ddeploy ${IMAGE_NAME} to production", ok: "approve"
            }
        }
        stage("deploy") {
            steps {
                sh """
                    echo "remvoing old container "
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                    echo "lzunch a new container..."
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p ${EXTERNAL_PORT}:3000 \
                        ${IMAGE_NAME}"""
            }
        }
        stage("verify") {
            steps {
                script {
                    def runningcontainer=sh(script:"""docker ps book-application""", returnStatus: true)
                    if (runningcontainer!=0){
                        error("test failed")
                    }
                }
            }
        }
    }
    post {
        always {
            echo "Pipeline finished"
            cleanWs()
        }
    }
}
