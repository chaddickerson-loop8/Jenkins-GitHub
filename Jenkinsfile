
// 📦 SUMMARY
// This code builds: A Jenkins Declarative Pipeline that builds a Java application JAR, builds and pushes a Docker image to Docker Hub, and includes a placeholder deploy stage.
// Language/Platform: Jenkins Declarative Pipeline with Maven and Docker CLI
// What you'll learn: Using Jenkins tools configuration, running Maven builds, authenticating Docker with credentials, building and pushing Docker images, and structuring multi-step pipelines.
// Outcome: The Java app is packaged as a JAR, a Docker image is built and pushed to Docker Hub with secure login, and the deploy stage is ready for future commands.
// Why this matters: Automates containerized application build and delivery, essential for modern DevOps workflows.


pipeline {                                 // Declares the Jenkins pipeline.
  agent any                               // Runs on any available Jenkins agent.

  tools {                                // Specifies tools to use in the pipeline.
    maven 'maven-3.9'                    // Uses Maven version named 'maven-3.9' configured in Jenkins.
  }

  stages {                               // Defines sequential stages.

    stage('Build jar') {                 // Builds the Java application JAR.
      steps {
        echo '🔧 Building the application...'   // Logs build start.
        sh 'mvn package'                        // Runs Maven package command to create JAR.
      }
    }

    stage('Build Image') {               // Builds and pushes a Docker image.
      steps {
        echo '🔧 Building the Docker Image'     // Logs Docker build start.

        withCredentials([usernamePassword(       // Securely injects Docker Hub credentials.
          credentialsId: 'docker-hub-credentials',       // Jenkins credentials ID for Docker Hub login.
          passwordVariable: 'PASS',
          usernameVariable: 'USER'
        )]) {

          sh 'docker build -t cdickersoncloudcoder/demo-app:jma-3.2 .'  // Builds Docker image tagged 'cdickersoncloudcoder/demo-app:jma-3.2'.
          sh 'echo $PASS | docker login -u $USER --password-stdin'     // Logs in to Docker Hub securely without exposing password in logs.
          sh 'docker push cdickersoncloudcoder/demo-app:jma-3.2'      // Pushes the Docker image to Docker Hub repository.
        }
      }
    }

    stage('Deploy') {                    // Placeholder for deployment commands.
      steps {
        echo '🚀 Deploying the application...'   // Logs deployment stage.
        // Add real deployment commands here
      }
    }
  }
}