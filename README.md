# CI/CD to Amazon ECS Fargate with CodePipeline (learning project)

Personal learning project (Dec 2024).
I built a container-based CI/CD pipeline on AWS by following the tutorial
[Deploy a Spring Boot microservice to AWS ECS with CodePipeline](https://youtu.be/ARGmrYFfv44).
The sample Spring Boot application comes from that tutorial; I set up the AWS side
(ECR, CodeBuild, CodePipeline, ECS Fargate) and adapted the build settings and endpoints.

## Flow

```
Git push → CodePipeline → CodeBuild (buildspec.yml)
         → Maven build → Docker image → Amazon ECR
         → imagedefinitions.json → ECS (Fargate) service update
```

## What each part does

| File | Role |
|---|---|
| `buildspec.yml` | Logs in to ECR, builds the JAR with Maven, builds and tags the Docker image, pushes it to ECR, and writes `imagedefinitions.json` for the ECS deploy step |
| `Dockerfile` | Packages the Spring Boot JAR into a Java 17 image (includes `curl` for the health check) |
| `src/main/java/.../TestController.java` | Simple REST endpoints (`/demo/data`, `/demo/message`, `/demo/message3`) used to confirm each deployment |

The ECS task definition uses this health check:

```
CMD-SHELL,curl -f http://localhost:8080/actuator/health || exit 1
```

`AWS_ACCOUNT_ID` is provided as an environment variable in the CodeBuild project, so no account details are stored in this repository.

## Tech

AWS CodePipeline, CodeBuild, Amazon ECR, Amazon ECS (Fargate), Docker, Java 17, Spring Boot, Maven
