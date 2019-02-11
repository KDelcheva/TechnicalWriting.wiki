## How to Create a Pull Request From a Forked Repository?

### Summary
Here you will see how to create a pull request from a forked repository. A **pull request** is needed when you want to propose changes to a GitHub repository. Once a pull request is created interested parties can review and approve your changes.
For public repositories, you need write access to the head or source branch to open a pull request. For organization-owned repos, you must be a member of this organization. If you don't have write access you can still propose changes making a pull request from a **forked repository**.

### Prerequisites
You need to have created a **fork (copy)** of the repository you want to propose changes to.  

### Steps
1. Navigate to the repository which you have forked.
2. Click on the _**New Pull Request**_ button. This is located in the upper left of the page, on the right of the Branch dropdown menu.
3. On the **Compare Changes** page click on the **compare across forks** link.
4. Open your Terminal (Mac/Linux) or Command Prompt (Windows).
5. **Navigate in the command line to the directory where you want to locate the cloned repository**.  
   * Enter the cd command and the path to the repository. Separate with "**\**" (in Command Prompt) and **"/"** (in Terminal)
   * _**example**_: "cd: c\users\[username]\[folder name]"
6. Type _**git clone**_ and paste the URL you copied from your GitHub. 
7. Hit _**Enter**_ to begin the cloning process. When the cloning is complete a message will appear in the command line. 

### Result

The local copy of the GitHub repository is created and the two repositories can sync between each other. 

### More 

If you don't have write access to the repository where you would like to make a pull request you will need to make a copy (fork) of the repository first. See:
How to create a pull request from a fork?