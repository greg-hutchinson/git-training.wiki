This scenario will give you an idea of how the local repository can look in different states even when connected to the same remote repository. We are going to assume that there are 2 people working (committing, pushing changes etc.) off of this remote repository. For the purposes of these scenarios, assume that their names are Reanne and Ally. Please Follow the instructions below.
- In your browser, log into github.com. Create a repository in Github - Call it playground, by following these [instructions](https://help.github.com/en/github/getting-started-with-github/create-a-repo). 
   - When creating this Repo, make sure to check the check-box labeled - Initialize this repository with a README
- On your local computer create a parent directory anywhere called **git-users**. Not root of course.
- Clone this repository using the command line or your favourite git client (Ex: Gitkraken). However, clone this onto your local drive under \users\. This should add a subdirectory under **git-users** called **playground**. Rename this subdirectory to **ally**.
- Now copy this whole subdirectory (using windows explorer or the command line) and rename it to **reanne**.

Now if we add/delete/change a file within the subdirectory **ally**, this will simulate as if **ally** was making changes on her own computer. Likewise, if we add/delete/change a file within the subdirectory **reanne**, this will simulate as if **reanne** was making changes on her own computer.

Confirm that the directory structure now looks like this:
- git-users\ally
- git-users\reanne

Both subdirectories should have the file README.MD in it. If all this is good, where are ready to proceed to the next step.


Now move on to the individual [Scenarios](https://github.com/greg-hutchinson/git-training/wiki/Scenarios)
