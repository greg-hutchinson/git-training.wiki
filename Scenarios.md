This assumes that you have finished the [Getting Started](https://github.com/greg-hutchinson/git-training/wiki/Getting-Started) section. This assumes that you are now using gitkraken as your git client.

Open each repository in its own tab within gitkraken. Since the repositories are named differently it will be easy to distinguish between whose changes are whose.

## Scenario 1 - Ally starts to work.
- Go into the subdirectory **users\ally** and using your favourite editor add the file a.txt. Put one line of text in this file.
   - Save the file.
   - Using Gitkraken, stage and commit the change. Do not forget to put a commit message in.
- You should now see a new **change set** (node) created in gitKraken that represents this addition. Now switch to the **reanne** tab within gitkraken. Notice that you do not see this node yet. (Since the changes are only local on **ally**'s machine.)
- Switch back to the other tab and click on the push button. This will push the changes to the remote machine. If you now switch back to **reanne** you will still not see this new node. (Note: There is a setting in Gitkraken that will automatically fast-forward you the most current **change-set**. So, you might see the node) If you don't see the node, you can always do a pull and this will pull down the new changes. You will have to check-out to the latest node to get the latest state.


## Scenario 2 - Both people work on separate files
- Make changes as Ally (Create ally.txt)
    - Commit the changes
    - DON'T push the changes yet

- Make changes as Reanne (Create reanne.txt)
        - Commit the changes
        - Push the changes immediately
- Now switch back to Ally and try and push the changes
    - What happens? You should receive an error stating that a remote repository
    can not contain two heads
    - Ally must now pull the changes (if Gitkraken has not already done so) and merge her changes. Depending on the Gitkraken settings it may automagically do this as well.

## Scenario 3 - Both people work on the same file
Please watch the video at [Merge Conflicts with gitKraken](https://www.gitkraken.com/resources/learn-git?utm_campaign=Learn%20Git%20with%20GitKraken&utm_medium=email&_hsenc=p2ANqtz-_jQlMgSlt4PzgS6TLI-L3qVPoM2AvmO5LHQPuc2CoJuk1bMHSsHJ9nQpS11olNrAc4ilYMsrou6C5boW4AxAAA8iftUQ_07BNSazu-WIDirbWjWio&_hsmi=85893000&utm_source=hs_email&utm_content=85734388&hsCtaTracking=b5b92b82-1424-485a-b74d-ec5e043c6425%7C99d00f4c-8345-4ca6-b990-0b3cc79bd080#advanced)

The steps in this scenario are going to be very similar to the previous one, however, both people are going to be working on the same file.

- Make changes as Ally (modify ally.txt line 1 and line 3)
    - Commit the changes
    - DONT push the changes yet

- Make changes as Reanne (modify ally.txt line 1 and line 2)
    - Commit the changes
    - Push the changes immediately
- Now switch back to Ally and try and pull the changes
    - Now attempt to do a merge. It should give you an error. You should be able to resolve the merge conflict now by following the instructions in the video.


## Scenario 4 - Need to go back to a previous point in time and apply a fix
This scenario demonstrates the need once in a while to go back to a particular point in time. Make some changes and then merge those changes into the master branch. This would be valid if you have code that has been deployed to a production environment, however, the 
- As Ally, reset your local branch to any previous commit node.  (Right mouse click on the node - > Reset Master to this commit -> Hard - discard all changes)
- Make changes as Ally (modify ally.txt)
- Commit the changes - You should now notice that there is a new node off of the node that you selected.
- Now what?
    - You would now deploy from this state (start a build)
    - Don't forget to merge this change in with the origin/master
