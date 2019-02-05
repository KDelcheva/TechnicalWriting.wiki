## How to Clone a GitHub Repository Using IntelliJ?

### Summary
When you create a repository on GitHub it exists only on GitHub as a remote repository and not on your computer. To copy this remote repository to your computer and make it a local repository you must walk through the steps of cloning a GitHub repository below. 

### Prerequisites
You need to have already created a repository on GitHub. Тhis is the repository that you will clone. You will also need to have _**Git**_ and _**IntelliJ**_ downloaded and installed on your PC. 

### Steps
1. Navigate to your repository on GitHub. 
2. Click on the _**Clone or Download**_ green button. 
3. In the _**Clone with HTTPS**_ section copy the URL in the box. 
4. In IntelliJ, from the main menu, choose **VCS -> Checkout from Version Control -> Git**. If no project is opened choose **Checkout from Version Control** -> **Git** on the **Welcome screen**
5. In the **Clone Repository** dialog paste the URL you copied in step 3. 
6. In the Directory field, choose the path to the folder where your local Git repository will be created.
7. Click **Clone**. If you want to create a IntelliJ IDEA project based on the sources you have cloned, click **Yes** in the confirmation dialog.

### Result

The local copy of the GitHub repository is created and the two repositories can sync between each other. 

### More 
[How to Clone a GitHub Project Using the Command Line?](https://github.com/KDelcheva/TechnicalWriting/wiki/How-to-Clone-a-GitHub-Repository-Using-the-Command-Line%3F)