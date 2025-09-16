// 📦 SUMMARY
// This code builds: A Jenkins pipeline that uses a shared library to build a Java jar, build & push a Docker image (with explicit login and push steps), and a placeholder deploy stage.
// Language/Platform: Jenkins Pipeline (Declarative Groovy) with Shared Library integration
// What you'll learn: How to call multiple shared library functions separately in a pipeline, configure Maven tool, and organize pipeline stages for build, Docker operations, and deployment.
// Outcome: The pipeline builds the Java jar, then runs Docker build, login, and push as distinct steps, finally preparing for deployment.
// Why this matters: Separating Docker login and push steps allows better control and reuse of login session, and shows modular shared library usage.


// ------------------------------
// 🧩 SHARED LIBRARY IMPORT
// ------------------------------
library identifier: 'jenkins-shared-library-jenkins-cicd@master', retriever: modernSCM(  // ✅ What it does: Imports a shared library from a GitLab repository at the `main` branch.
  [$class: 'GitSCMSource',                                                  // 🧠 Why it matters: Enables use of reusable pipeline functions like `buildJar()` and `buildImage()` defined externally.
   remote: 'https://gitlab.com/devops-portfolio2711037/8-build-automation-cicd-with-jenkins/jenkins-shared-library-jenkins-cicd.git',
   credentialsId: 'gitlab-credentials']                                     // ✅ What it does: Uses Jenkins credentials for GitLab authentication to access the repo securely.
)

// ------------------------------
// 🧩 PIPELINE DEFINITION
// ------------------------------
pipeline {
  agent any                                                               // ✅ Runs on any available Jenkins agent.

  tools {
    maven 'maven-3.9'                                                    // ✅ Use Maven tool version 3.9 configured in Jenkins.
  }

  stages {
    stage("build jar") {
      steps {
        buildJar()                                                       // ✅ Calls shared library function to build Java jar.
      }
    }

    stage("build and push image") {
      steps {
        buildImage('cdickersoncloudcoder/demo-app:jma-4.6')              // ✅ Calls shared library function to build Docker image with specified tag.
        dockerLogin()                                                    // ✅ Calls shared library function to login to Docker Hub securely.
        dockerPush('cdickersoncloudcoder/demo-app:jma-4.6')             // ✅ Calls shared library function to push the Docker image.
      }
    }

    stage("deploy") {
      steps {
        echo "🚀 Deployment steps will go here"                         // ✅ Placeholder for deployment logic.
      }
    }
  }
}

// ------------------------------
// ▶️ HOW TO RUN / EXECUTE THIS CODE
// ------------------------------
// 1️⃣ Commit this Jenkinsfile to your project repository.
// ✅ Triggers Jenkins to run the pipeline on branch or PR events.

// 2️⃣ Make sure Jenkins global tools have Maven 3.9 configured.
// ✅ Ensures Maven commands work as expected.

// 3️⃣ Ensure your shared library in GitLab contains functions:
// - buildJar()
// - buildImage(String imageName)
// - dockerLogin()
// - dockerPush(String imageName)
// ✅ So these calls succeed during pipeline execution.

// 4️⃣ Trigger the pipeline manually or via SCM webhook.

// ------------------------------
// ✅ NOTES / GOTCHAS / TIPS
// ------------------------------
// - Separate `dockerLogin()` and `dockerPush()` allows reuse of login session if pushing multiple images.
// - Make sure Jenkins agents have Docker CLI installed and permissions to run Docker commands.
// - The image tag `'cdickersoncloudcoder/demo-app:jma-3.5'` should match your Docker Hub repo and tag naming.
// - Replace the GitLab repo URL and credentials ID with your actual values.
