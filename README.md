Demo Project
	- Dynamically Increment Application Version

Technologies Used
	- Jenkins, Docker, GitLab, Git, Java, Maven

Project Description
	- Configure CI step: Increment patch version
	- Configure CI step: Build Java application and clean old artifacts
	- Configure CI step: Build image with dynamic Docker image tag
	- Configure CI step: Push image to private DockerHub repository
	- Configure CI step: Commit version update of Jenkins back to Git repository
	- Configure Jenkins pipeline to not trigger automatically on CI build commit to avoid commit loop


- Configure CI step: Increment patch version

```bash
stage('increment version') {
	steps {
		script {
			echo 'incrementing app version'
			sh 'mvn build-helper:parse-version version:set \
			    -DnewVersion\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
			    version commit'
			def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
			def version = matcher[0][1]
			env.IMAGE_NAME = "$version-$BUILD_NUMBER"
		}
	}

}
```

- Configure CI step: Build Java application and clean old artifacts
	- use "mvn clean package" instead of "mvn package"
	- clean : This phase cleans the project by deleting the target directory, which is where Maven stores compiled code, packaged applications, and other build artifacts. This ensures that any previous build artifacts are removed, allowing for a fresh build.


- Configure CI step: Build image with dynamic Docker image tag
	- update "build image" stage of jenkinsfile
```bash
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
```

	- Adjust Docker File
		- instead of hardcoding, change to below
			- OLD : COPY ./target/java-maven-app-1.1.0-SNAPSHOT.jar /usr/app/ 
			- NEW : COPY ./target/java-maven-app-*.jar /usr/app
		- instead of hardcoding, change to below
			- OLD : ENTRYPOINT ["java", "-jar", "java-maven-app-1.1.0-SNAPSHOT.jar"]
		- NEW : CMD java -jar java-maven-app-*.jar

- Configure CI step: Push image to private DockerHub repository

```bash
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
```
- Configure CI step: Commit version update of Jenkins back to Git repository
	-Add stage "commit version update"

```bash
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

```


- Configure Jenkins pipeline to not trigger automatically on CI build commit to avoid commit loop
	- Install "Ignore Committer Strategy"
	- Manage Jenkins > Available plugins 
		- Search "Ignore Committer Strategy" and install

	- Navigate to branch source
		- Build strategies
			- Ignore Committer Strategy
				- Don't trigger build for pushes..
					- jenkins@mail.com
			- Tick "Allow build when a changeset..."

## Additional Notes :

mvn: This is the command to run Maven, a build automation tool used primarily for Java projects.

build-helper:parse-version: This part of the command uses the build-helper plugin to parse the version of the project defined in the pom.xml. It extracts major, minor, and incremental version numbers.

versions:set: This command is from the versions Maven plugin. It sets the project's version to a new value.

-DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.minorVersion}.\${parsedVersion.nextIncrementalVersion}:

This sets the new version based on the parsed version components.
It constructs a new version string in the format major.minor.incremental, utilizing the parsed values obtained from the previous step.
versions:commit: This command commits the changes made by versions:set, ensuring that the new version is saved in the pom.xml.


t## Background Information
	- Each build tool or package manager tool keeps a version
		- Gradle
			- build.gradle
		- npm
			- package.json
		- Maven
			- pom.xml
	- 3 parts of a version	
		- Major.Minor.Patch-Suffix
			- Major : big changes
			- Minor : backward-compatible changes, 
			- Patch : minor changes, bug fixes
			- Suffix : More information

