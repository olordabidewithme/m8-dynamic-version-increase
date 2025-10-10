pipeline {   
    agent any
    tools {
        maven 'maven-3.9.2'
    }
    stages {
        stage("increment version") {
            steps {
                script {
                    echo 'incrementing app version....'
                    // Increment the version using Maven
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit'

                    // Read version from pom.xml
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_NAME = "$version-$BUILD_NUMBER"	
                }
            }
        }
        stage("build jar") {
            steps {
                script {
                    echo 'building the application...'
                    // Clean and package the application
                    sh 'mvn clean package'
                }
            }
        }

        stage("build image") {
            steps {
                script {
                    echo "building the docker image..."
                    // Use credentials to log in and push the Docker image
                    withCredentials([usernamePassword(credentialsId: 'docker-hub-repo', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                        sh "docker build -t olordabidewithme/demo-app:$IMAGE_NAME ."
                        sh 'echo $PASS | docker login -u $USER --password-stdin'
                        sh "docker push olordabidewithme/demo-app:$IMAGE_NAME"
                    }	
                }
            }
        }

        stage("deploy") {
            steps {
                script {
                    echo 'deploying the application...'
                    // Add deployment logic here, e.g., using kubectl or similar
                }
            }
        }               
    }
}
