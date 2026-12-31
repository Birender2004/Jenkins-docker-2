pipeline{
    agent any

    stages{
        stage("Starting jenkins pipeline"){
            steps{
                echo "The jenkins pipeline is starting."
            }
        }

        stage("Building docker image"){
            steps{
                sh 'docker build -t mydemo-app .'
            }
        }

        stage("Running the image"){
            steps{
                sh 'docker rm -f myDemo || true'
                sh 'docker run -d -p 5000:5000 --name myDemo mydemo-app'
            }
        }

        stage("Tagging the image"){
            steps{
                sh 'docker tag mydemo-app birender2026/mydemo-app:v1'
            }
        }

        stage("Pushing image"){
            steps{
                withCredentials([usernamePassword(credentialsId: "docker", usernameVariable: "user", passwordVariable: "pass")]){
                    sh 'echo "$pass" | docker login -u "$user" --password-stdin'
                    sh 'docker push birender2026/mydemo-app:v1'
                }
            }
        }
    }

        post{
            success{
                echo "Yesssssssssssss Successsssssssss"
            }
            failure{
                echo "Noooooooooooooooo..... Failure................"
            }
        }
}