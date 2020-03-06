This scenario will give you an idea of how the local repository can look in different states even when connected to the same remote repository. We are going to assume that there are 2 people working (committing, pushing changes etc.) off of this remote repository. For the purposes of these scenarios, assume that their names are Reanne and Ally. Please Follow the instructions below.
- Create a repository in Github - Call it playground (When creating this Repo, make sure to check the check-box labeled - Initialize this repository with a README 
- On your local computer create a parent directory anywhere called **users** 
- Create two subdirectories under **users**. One called **ally** and one called **reanne**. Each subdirectory will contain the clone of the same remote repository. However, we will use this structure to simulate **ally** doing work and **reanne** doing work. (i.e When we change/add files within these individual subdirectories and commit/push the changes, it will just be as if one of the users had done that.
- Clone this repository using the command line or your favourite git client (Ex: Gitkraken). However, clone this onto your local drive under \users\ally\
- Do the above step again, however this time clone the repository to \users\reanne.

Confirm that the directory structure now looks like this:
- users\ally\playground
- users\reanne\playground

If all this is good, where are ready to proceed to the next step.

