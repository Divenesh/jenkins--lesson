# Jenkins Local CI/CD tutorial


Why Jenkins?

There is alot tools for local CI/CD like Travis CI, Github Actions and etc. I prefer Jenkins as it simple and easy setup and supports extensive tools for customization.

Benefits from Jenkins

1. Able to achieve local CI/CD
2. Periodic check on the repository commits and pull the code.
3. Pull the repository whenever commits happens.
4. Directly create Docker Images and host it.


How to Run the Program.

1. Install Jenkins

Visit the official Jenkins Documentation to install into your machine: https://www.jenkins.io/download/


For mac users, it is recommended to use Homebrew:

brew install jenkins-lts


2. Start the Jenkins server.

Run the Jenkins server in the background.

brew services start jenkins-lts


3. Run the Web Application

    1. Navigate to http://localhost:8080
    2. You will encounter Unlock Situation as image below.

<img src='Images/Unlock-Jenkins.png'/>

    1. Copy the Admin password from the file stated in the path.
    2. Install the suggested plugins.
    3. Once installation completed, Create username, password and full name.
    4. Now you successfully installed Jenkins into localhost.

1. Docker installation.

In some machine, Docker is not directly recognised in the Jenkins. Please refer to this link to modify the docker path in jenkins

https://stackoverflow.com/questions/40043004/docker-command-not-found-mac-mini-only-happens-in-jenkins-shell-step-but-wo/58688536#58688536

! Make sure docker installed in the machine.


5. Creating Pipeline

    1. Create New Item, enter the pipeline name and choose pipeline as the item type.

<img src='Images/Creating-New-Pipeline.png'/>

    2. Setup the configurations as image below.

<img src='/'>

<img src='/'>

<img src='/'>

! Select Build Periodically if you want to build in a specified time range.
! Select Poll SCM for build after every post-hooks.

6. Creating JenkinsFile







