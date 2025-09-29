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
