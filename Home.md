Git Concepts : 

**Standards and Guidelines that needs to be followed in Git :** 

1. Please create your own  respective feature branch before working on any feature / issue. 
2. While creating your branch, lets follow one common naming convention .
     e.g  psbabin_login (username + functionality on which you are working)
3. Please give proper meaningful commit message while committing your code. 
4. Also, before pushing your code to your branch, take pull from from the origin branch where you have your all updated code [It can be master, uat, sit any branch]. 
 After taking pull from the origin branch, checkout to your branch and merge it. And now you can push your code to your branch.

5. Please don't use Git UI for pushing your code. Will stick to git command line approach only
     for better understanding and practice. 


* Git Commands * 

* **Steps for taking the code from azure repository to your local machine** : 

1. Login to your github account and go to the repositories option .
2. Click on the clone option and copy the url from there. 
3. Now come to your local machine and run this cmd on command prompt. 
    git clone (paste the clone url which you have copied from azure) 
4. It will create the project folder in your local machine. 
5. Go into that project folder and run this cmd : git branch 
6. you will see only master branch there as of now.
7. now run this cmd : git checkout master
8. After that run this : git pull origin master.
* git fetch origin
* git checkout dev

9. Now create a new branch from it by running this cmd : git checkout -b new_branch_name
10 . Run this cmd :  git branch  (make sure it will display the newly created branch)
11. now run this cmd : npm install 
12. Now you are good to go and start working on your requirements.

* **Steps for Pushing your changes/ code to the Git** : 

1. git branch   (Make sure you are working on your branch only :) )
2. git status   (It Will list all the files on which you have made any changes)
3. git add .  or git add --all
4. git commit -m "some meaningful message here related to your task"
5. git push origin (give your branch name)
6. Now Go to github and click on your repo, click on New Pull Request Option
7. Create a pull request from your branch --> sit / uat/ dev etc (depends)

Note : try to run git branch and git status command frequently for the safer side :)

* **Steps For taking the Pull from master and then merge it to your branch**. 

1. git checkout master 
2. git pull origin master
3. git checkout (your_branch_name)
4. git merge master  
Note : here I have written master branch for your understanding, it can uat, sit or any other origin branch from where you have created your own branch. 

* **Steps for resolving the conflicts in Git** :  

First of all, Conflict in git means, lets say two or more people are working on same project and working on same functionality. so there are more  chances that, they will have a change in the same file. so when you try to push your code to git and the one who is also working on the same module might have push his code earlier than you, so  git will get confused to whose code it should accept. That's why it gives you conflict.
*  Considering the scenario , where you have created a Pull Request of your branch to Master branch and while merging if conflicts occurs, then follow below steps on your local machine.
1. git checkout master  (here instead of master , it might be sit / uat / dev etc )
2. git pull origin master
3. git checkout (give here your branch name where conflict occurs)
4. git merge master 
5. After running the above commands, on your local machine it will give you the same conflicts. 
6. Go to that file and resolve it by accepting the code you want.   
7. once conflict is resolve , run this cmd : git status
8. git add .
9. git commit -m "conflict resolved"
10. git push origin (your_branch_name) 
Note :  I am using master branch reference here just for understanding, it can be any origin branch (uat / sit / dev etc).

**Some basic  git commands with their meaning :** 

1. **Command to create new git branch** : 
 git checkout -b give_new_branch_name_here   
 
2. **Command to switch to any branch** : 
git checkout branch_name_you_want_to switch

3. **Command to see the difference in your file you worked on** :
 git status 

  git diff paste_the_file_path_here_you_want_to_See

4. **Command to checkout / remove file you dont want** : 
git status

git checkout paste_the_file_path_here_you_want_to_remove

5. **Command to get all git branches to your local machine** :
git fetch origin 

6. **Command to delete local git branch** : 
git branch -d <branch_name>