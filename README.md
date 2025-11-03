# 🧩 Jenkins Local CI/CD Tutorial

## 🚀 Why Jenkins?

There are many tools available for local CI/CD — such as **Travis CI**, **GitHub Actions**, and others.
However, **Jenkins** stands out as a preferred choice due to its **simplicity**, **flexibility**, and **extensive support for customization**.

### ✅ Benefits of Jenkins

1. Enables **local CI/CD** automation.
2. Performs **periodic checks** on repository commits and pulls new changes automatically.
3. Triggers builds **whenever a commit is pushed**.
4. Can **build Docker images** and **host containers** directly.

---

## ⚙️ How to Run the Program

### 1️⃣ Install Jenkins

Refer to the official Jenkins documentation for installation:
🔗 [Jenkins Installation Guide](https://www.jenkins.io/download/)

#### For macOS users:

```bash
brew install jenkins-lts
```

---

### 2️⃣ Start the Jenkins Server

Run Jenkins in the background:

```bash
brew services start jenkins-lts
```

---

### 3️⃣ Run the Web Application

1. Navigate to [http://localhost:8080](http://localhost:8080)

2. You will see the **Unlock Jenkins** screen as shown below:
   
   <img src = "Images/Unlock-Jenkins.png" height="400">

3. Copy the **Administrator password** from the file path displayed on the screen.

4. Click **Install suggested plugins**.

5. After installation, create your **username**, **password**, and **full name**.

6. You’ve successfully installed Jenkins on your local machine!

---

### 4️⃣ Install Docker

In some environments, Jenkins may not recognize the `docker` command automatically.
If you encounter this issue, refer to the following solution:

🔗 [Fix “Docker command not found” in Jenkins (macOS)](https://stackoverflow.com/questions/40043004/docker-command-not-found-mac-mini-only-happens-in-jenkins-shell-step-but-wo/58688536#58688536)

> ⚠️ Ensure that Docker is properly installed and running on your system.

---

### 5️⃣ Creating a Pipeline

1. Click **New Item** and enter a name for your pipeline.

2. Select **Pipeline** as the project type.

    <img src = "Images/Creating-New-Pipeline.png" height="400">

3. Configure the pipeline as shown:

    <img src = "Images/Pipeline-Informations.png" height="400">
    <img src = "Images/Pipeline-Information2.png" height="400">

> 💡 **Tips:**
>
> * Enable **Build Periodically** to schedule builds at specific intervals.
> * Enable **Poll SCM** to trigger builds after each commit or post-hook.

<img src = "Images/Pipeline-Informations3.png" height="400">

> 🔐 Add credentials if your repository is private (see Section 6).

<img src = "Images/Pipeline-Informations4.png" height="400">

---

### 6️⃣ Creating Credentials

1. Go to the **Credentials** section (accessible from the top-right user icon).

2. Add your **repository credentials** and **Docker Hub credentials** as shown below:

<img src = "Images/Create-Credential-Page.png" height="300">

1. Once created, note down the **Credential ID** for Docker — it will be required later.

<img src = "Images/Credential-Page.png" height="300">

---

### 7️⃣ Creating a Jenkinsfile

A sample Jenkinsfile structure is shown below:

<img src = "Images/Jenkinsfile.png" height="400">

In your `Jenkinsfile`:

* Update the **image name**, **container name**, and **credentials ID** as required.

> 📄 For your convenience, the sample Jenkinsfile is included in this repository.

---

### 8️⃣ Deploy the Pipeline

1. Once the `Jenkinsfile` is uploaded to your repository, Jenkins will:

   * Pull the latest code.
   * Build the project.
   * Create and run a Docker image locally.

<img src = "Images/Build.png" height="250">

2. You can monitor build progress and history in the **Pipeline Dashboard**.

<img src = "Images/Pipeline-Page-Builds.png" height="400">

---