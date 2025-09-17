// 📦 SUMMARY
// This Jenkins pipeline automates the full CI/CD flow for a Maven Java project:
// 1️⃣ Automatically increments the project's patch version
// 2️⃣ Builds the JAR using Maven
// 3️⃣ Builds a Docker image containing the JAR
// 4️⃣ Pushes the Docker image to Docker Hub
// 5️⃣ Commits the updated version back to GitLab
// Why this matters: Avoids manual errors, ensures reproducible builds, and prepares artifacts for deployment.

// ------------------------------
// 🧩 PIPELINE DEFINITION
// ------------------------------
pipeline {
    agent any
    // ✅ What it does: Tells Jenkins to run the pipeline on any available agent (server or node).
    // 🧠 Why it matters: Flexibility — doesn't tie the job to a specific agent.

    tools {
        maven 'maven-3.9'
        // ✅ What it does: Uses the Maven installation configured in Jenkins labeled "maven-3.9".
        // 🧠 Why it matters: Ensures every build uses the same Maven version for consistent results.
    }

    stages {

        // ------------------------------
        // Stage 1: Increment version
        // ------------------------------
        stage('increment version') {
            steps {
                script {
                    echo 'Incrementing app version...'
                    // ✅ Prints a message to Jenkins console
                    // 🧠 Helps you know which stage is currently running

                    // Increment the Maven project version automatically
                    sh '''
                    mvn build-helper:parse-version versions:set \
                    -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.nextIncrementalVersion} \
                    versions:commit
                    '''
                    // ✅ What it does:
                    // 1. `build-helper:parse-version` breaks pom.xml version into major, minor, patch
                    // 2. `versions:set` sets a new version using the parsed values and increments patch
                    // 3. `versions:commit` writes the new version back to pom.xml
                    // 🧠 Why it matters: Automates versioning, no manual editing needed, ensures each build is traceable

                    // Read the new version from pom.xml to use in Docker tag
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.IMAGE_VERSION = "${version}-${BUILD_NUMBER}"
                    // ✅ What it does: Extracts version from pom.xml and combines it with Jenkins build number
                    // 🧠 Why it matters: Creates a unique Docker tag per build, which helps with version tracking
                }
            }
        }

        // ------------------------------
        // Stage 2: Build the application
        // ------------------------------
        stage('build app') {
            steps {
                script {
                    echo 'Building the application...'
                    // ✅ Shows which stage is running

                    sh 'mvn clean package'
                    // ✅ What it does: Cleans previous build files and packages the Java app into a JAR
                    // 🧠 Why it matters: Ensures a fresh, reproducible artifact is created for Docker
                }
            }
        }

        // ------------------------------
        // Stage 3: Build Docker image
        // ------------------------------
        stage('build image') {
            steps {
                script {
                    echo "Building the Docker image..."
                    // ✅ Logs message

                    // Use stored Docker Hub credentials to build, login, and push image
                    withCredentials([usernamePassword(credentialsId: 'dockerhub credentials', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                        sh "docker build -t cdickersoncloudcoder/demo-app:${IMAGE_VERSION} ."
                        // ✅ Builds the Docker image and tags it with the new version
                        // 🧠 Why: The JAR is packaged into the image ready for deployment

                        sh 'echo $PASS | docker login -u $USER --password-stdin'
                        // ✅ Logs into Docker Hub using secure credentials
                        // 🧠 Why: Needed before pushing images to Docker Hub

                        sh "docker push cdickersoncloudcoder/demo-app:${IMAGE_VERSION}"
                        // ✅ Pushes the image to Docker Hub
                        // 🧠 Why: Makes it available for deployment on any host or Kubernetes cluster
                    }
                }
            }
        }

        // ------------------------------
        // Stage 4: Deploy (placeholder)
        // ------------------------------
        stage('deploy') {
            steps {
                script {
                    echo 'Deploying Docker image...'
                    // ✅ Logs deployment stage
                    // 🧠 Placeholder: Here you would add commands to deploy the Docker image
                    // For example: `kubectl apply`, `ecs-cli compose up`, or Helm commands
                }
            }
        }

 stage('commit version update') {
    steps {
        script {
            echo 'Committing version update back to GitLab...'
            // ✅ What it does: Prints a message in Jenkins console to indicate this stage is running.
            // 🧠 Why it matters: Helps you and other developers see what the pipeline is doing.

            // Use GitLab credentials stored securely in Jenkins
            withCredentials([usernamePassword(credentialsId: 'gitlab-credentials', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                // ✅ What it does: Retrieves username and password for GitLab from Jenkins credentials.
                // 🧠 Why it matters: Keeps sensitive credentials secure instead of hardcoding them.

                sh 'git config --global user.email "jenkins@example.com"'
                // ✅ Sets the global Git email for commits made by this Jenkins agent.
                // 🧠 Why it matters: Git requires an email for each commit to identify the author.

                sh 'git config --global user.name "jenkins"'
                // ✅ Sets the global Git username for commits.
                // 🧠 Why it matters: Commits will show a recognizable author, e.g., Jenkins.

                sh 'git status'
                // ✅ Shows current status of files in Git (which files are changed).
                // 🧠 Why it matters: Useful for debugging to confirm which files are staged or modified.

                sh 'git branch'
                // ✅ Lists local branches in the repository.
                // 🧠 Why it matters: Lets you verify which branch Jenkins is on before pushing changes.

                sh 'git config --list'
                // ✅ Shows current Git configuration.
                // 🧠 Why it matters: Confirms that username/email are set correctly and helps debug issues.

                // ------------------------------
                // Update remote URL with credentials
                // ------------------------------
                sh "git remote set-url origin \"https://${USER}:${PASS}@gitlab.com/devops-portfolio2711037/8-build-automation-cicd-with-jenkins/java-maven-app-jenkins-cicd-9-8-25.git\""


                // ✅ What it does: Changes the `origin` remote URL to include Jenkins credentials.
                // 🧠 Why it matters: Allows `git push` to authenticate automatically without prompting for username/password.
                // How: ${USER} and ${PASS} are injected from Jenkins credentials. This ensures CI/CD can push changes securely.

                sh 'git add .'
                // ✅ Stages all modified files (e.g., updated pom.xml) for commit.
                // 🧠 Why it matters: Only staged files are included in the commit, so the version bump is saved.

                sh 'git commit -m "ci: version bump"'
                // ✅ Creates a Git commit with the message "ci: version bump".
                // 🧠 Why it matters: Tracks version changes in Git history for traceability.

                sh 'git push origin HEAD:jenkins-jobs'
                // ✅ Pushes the commit to the remote branch `jenkins-jobs`.
                // 🧠 Why it matters: Updates the remote repository with the new version so that other developers and pipelines have the latest pom.xml version.
            }
        }
    }
}



    }
}

// ------------------------------
// ▶️ HOW TO RUN / EXECUTE
// ------------------------------
// 1️⃣ Ensure Jenkins agent has Maven, Docker, and Git installed.
// 2️⃣ Create Jenkins credentials for Docker Hub and GitLab.
// 3️⃣ Commit this Jenkinsfile to the project root.
// 4️⃣ Trigger the pipeline manually or via webhook.
// ✅ Outcome: The pipeline bumps version → builds JAR → builds Docker image → pushes to Docker Hub → commits new version.

// ------------------------------
// ✅ NOTES / TIPS
// ------------------------------
// - Escaping in Maven command (\\\${parsedVersion...}) is needed for multi-line shell scripts.
// - Replace Docker Hub username ('cdickersoncloudcoder') and GitLab URL with your own.
// - Add a pre-check stage for `git clean` to avoid conflicts.
// - You can expand 'deploy' stage with Kubernetes, ECS, or other deployment tools.
