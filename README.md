# DevOps Course Project: myapp

A Maven-based Java web application (WAR) deployed through an automated CI/CD pipeline
(Jenkins -> Docker Hub -> Kubernetes) for CSCI 475.

## Build with Maven

    mvn clean verify

This compiles the code, runs the JUnit tests, and produces target/myapp.war.

## Main project files

| File | Purpose |
|---|---|
| pom.xml | Maven build configuration |
| src/ | Application source and tests |
| Dockerfile | Builds the Tomcat-based Docker image |
| .dockerignore | Files excluded from the Docker build context |
| Jenkinsfile | Jenkins pipeline definition |
| k8s/deployment.yaml | Kubernetes Deployment |
| k8s/service.yaml | Kubernetes Service (NodePort) |
