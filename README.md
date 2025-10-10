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


## Background Information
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
	- Increment vresion
		- Jenkins 
```bash
mvn build-helper:parse-version versions:set /

-DnewVersion=\${parsedVersion.majorVersion}.\${parsedVersion.minorVersion}.\${parsedVersion.nextIncrementalVersion} /

versions:commit
```

## Integration with Jenkins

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
stage('build app') {
	steps {
		script {
			echo 'building the application'
			sh 'mvn package'
		}
	}

}
```

## Adjust Docker File
	- instead of hardcoding, change to below
		- OLD : COPY ./target/java-maven-app-1.1.0-SNAPSHOT.jar /usr/app/ 
		- NEW : COPY ./target/java-maven-app-*.jar /usr/app
	- instead of hardcoding, change to below
		- OLD : ENTRYPOINT ["java", "-jar", "java-maven-app-1.1.0-SNAPSHOT.jar"]
		- NEW : CMD java -jar java-maven-app-*.jar

## Clean package before package
	- mvn clean package
	- clean : This phase cleans the project by deleting the target directory, which is where Maven stores compiled code, packaged applications, and other build artifacts. This ensures that any previous build artifacts are removed, allowing for a fresh build.


## Add stage "commit version update"

## Install "Ignore Committer Strategy"
	- Manage Jenkins > Available plugins 
		- Search "Ignore Committer Strategy" and install

## Navigate to branch source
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


testing: testing
