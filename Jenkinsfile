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

        stage("build and push image") {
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

	stage("commit version update") {
            steps {
		script {
			withCredentials([usernamePassword(credentialsId: 'git-credentials', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
				sh 'git config --global user.email "jenkins@example.com"'
				sh 'git config --global user.name "jenkins"'
				sh 'git status'
				sh 'git branch'
				sh 'git config --list'
				sh 'git remote set-url origin https://${USER}:${PASS}@github.com/olordabidewithme/m8-dynamic-version-increase.git'
				sh 'git add .'
				sh 'git commit -m "ci : version bump"'
				sh 'git push origin HEAD:main'
                    	}
	
                }
	    }
	}               
    }
}
