# CSCI 475 DevOps Course Project: myapp

A Maven-based Java web application deployed through an automated CI/CD pipeline using Jenkins, Docker, and Kubernetes.

## Project Overview

This project demonstrates how to automate the process of building, containerizing, and deploying a Java web application.

The application is built using Maven, packaged as a WAR file, and deployed to Kubernetes through a Jenkins pipeline. Docker is used to package the application into a container image, which is published to Docker Hub.

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| Java | Application development |
| Maven | Builds and packages the application |
| Jenkins | Automates the CI/CD pipeline |
| Docker | Packages the application into a container image |
| Docker Hub | Stores the published Docker image |
| Kubernetes | Deploys and manages the application |
| GitHub | Stores the application source code and configuration files |

## CI/CD Pipeline

The Jenkins pipeline automates the following steps:

1. Retrieve the application source code from GitHub.
2. Build and test the application using Maven.
3. Build a Docker image containing the application.
4. Authenticate to Docker Hub and publish the image.
5. Deploy the application to Kubernetes using the Deployment and Service manifests.
6. Verify the deployment and confirm that the application Pods are Ready.

The Docker image is published to the following repository:

[Docker Hub Repository](https://hub.docker.com/r/vulkanyte/myapp)

The published image uses the tag `3`.

## Building the Application with Maven

### Prerequisites

- Java Development Kit (JDK)
- Apache Maven
- Git

### Clone the Repository

```bash
git clone https://github.com/Vulkanyte/DevOpsCourseProject.git
cd DevOpsCourseProject
```

### Build the Application

Run the following Maven command from the project directory:

```bash
mvn clean verify
```

This command cleans the previous build output, compiles the application, runs the configured tests, and packages the application.

After a successful build, the generated WAR file is located in the `target/` directory.

```text
target/myapp.war
```

## Main Project Files

| File or Directory | Description |
|---|---|
| `pom.xml` | Defines the Maven project configuration, dependencies, and build process. |
| `src/` | Contains the Java application source code and tests. |
| `Dockerfile` | Defines how the application is packaged into a Docker image. |
| `.dockerignore` | Specifies files and directories excluded from the Docker build context. |
| `Jenkinsfile` | Defines the Jenkins pipeline stages used to build, publish, and deploy the application. |
| `k8s/deployment.yaml` | Defines the Kubernetes Deployment used to run the application Pods. |
| `k8s/service.yaml` | Defines the Kubernetes Service used to provide access to the application. |
| `.gitignore` | Specifies files and directories that Git should ignore. |
| `README.md` | Provides project information, build instructions, and documentation. |

## Docker Image

The application is packaged into a Docker image and published to Docker Hub.

**Image:** `vulkanyte/myapp:3`

[View the Docker Hub Repository](https://hub.docker.com/r/vulkanyte/myapp)

Kubernetes retrieves this image from Docker Hub when creating the application Pods.

## Kubernetes Deployment

The application is deployed to Kubernetes using the configuration files located in the `k8s/` directory.

The Deployment defines the application container and the Docker image used to create the Pods.

The Service provides a consistent way to access the deployed application.

Jenkins applies the Kubernetes configuration files as part of the automated pipeline and verifies that the Deployment completes successfully.

## Repository

GitHub: [DevOpsCourseProject](https://github.com/Vulkanyte/DevOpsCourseProject)

Docker Hub: [vulkanyte/myapp](https://hub.docker.com/r/vulkanyte/myapp)
