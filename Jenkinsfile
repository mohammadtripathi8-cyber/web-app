
pipeline {
	agent any
	stages {
		stage("Fetch code") {
			steps {
				git branch: 'main', url:'https://github.com/mohammadtripathi8-cyber/web-app.git'
			}
		}
		stage("Build Docker Image") {
                        steps {
				sh 'docker build -t mhdtri/web-app:${BUILD_NUMBER} .'

                        }
                }
		stage("Login to Docker hub") {
                        steps{
				script {
					withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
						sh 'echo "${DOCKER_PASSWORD}" | docker login -u "$DOCKER_USERNAME" --password-stdin'
					}
				} 
			}
                }
		stage("Push image to Docker hub") {
                        steps {
				sh 'docker push mhdtri/web-app:${BUILD_NUMBER}'
                        }
                }
		stage("Update image to minikube") {
			steps{
				sh 'kubectl set image deployment web-app nginx=mhdtri/web-app:${BUILD_NUMBER}'
			}
		}

	}
}



