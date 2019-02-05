## How to Clone a GitHub Repository Using the Command Line?

### Summary
When you create a repository on GitHub it exists only on GitHub as a remote repository and not on your computer. To copy this remote repository to your computer and make it a local repository you must walk through the steps of cloning a GitHub repository below. 

### Prerequisites
You need to have already created a repository on GitHub. Тhis is the repository that you will clone. You will also need to have _**Git**_ downloaded and installed on your PC. 

### Steps
1. Navigate to your repository on GitHub. 
2. Click on the _**Clone or Download**_ green button. 
3. In the _**Clone with HTTPS**_ section copy the URL in the box. 
4. Open your Terminal (Mac/Linux) or Command Prompt (Windows).
5. **Navigate in the command line to the directory where you want to locate the cloned repository**.  
   * Enter the cd command and the path to the repository. Separate with "**\**" (in Command Prompt) and **"/"** (in Terminal)
   * _**example**_: "cd: c\users\[username]\[folder name]"
6. Type _**git clone**_ and paste the URL you copied from your GitHub. 
7. Hit _**Enter**_ to begin the cloning process. When the cloning is complete a message will appear in the command line. 

### Result

The local copy of the GitHub repository is created and the two repositories can sync between each other. 

### More 
[How to Clone a GitHub Repository Using IntelliJ?](https://github.com/KDelcheva/TechnicalWriting/wiki/How-to-Clone-a-GitHub-Repository-Using-IntelliJ%3F)