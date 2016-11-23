I put a quick instruction below for you to start with:

#Set up GitHub on your computer:
Assuming you have created your account, follow the instruction through the link below to set up gitup in your computer:

  https://help.github.com/articles/set-up-git/

#Fork the Repo:

You should be able to open the link below:

  https://github.com/yezhihong/XGT2

On the top right corner you should see three buttons, "Watch", "Star" and "Fork". Click "Fork" to create a copy of the entire files to your own account, so you have full permission to make any changes without affecting the original repo. Assuming your user-name is "USERNAME", your own repo should look like:

  https://github.com/USERNAME/XGT2

In the SSH format, it looks like:

`  git@github.com:USERNAME/XGT2.git`

Detailed instruction is here:

  https://help.github.com/articles/fork-a-repo/

#Make a copy to your local PC (I suggest you start from here within a new directory):

Assuming you use a terminal and work through SSH, create a directory where you want to store the files on the repo, go to this directory, and type in the command in the terminal:

`git clone git@github.com:USERNAME/XGT2.git`

It will create a subdirectory, called "./XGT2/", and all files are stored in there, together with the default remote url. Check it by typing:

`git remote -v`

It should show something like:

`origin git@github.com:USERNAME/XGT2 (fetch)`

`origin git@github.com:USERNAME/XGT2 (push)`

The default remote url is named as "origin" with the default branch, "master". You can create other branch but for a single person repo, "master" branch is good enough.

#Change and commit
Now you have all files and you can start to edit things. For example, you have edited "intro.tex" and added a graphic call "theory.pdf", and you want to commit the change to the repo, type:

`git add intro.tex theory.pdf`

Or if you are as lazy as me, type:
 
 `git add *`

Then

`git commit -m "edited intro.tex and added theory.pdf"`

Or what I did most of time is this (but you need to point out which editor github is calling):

`git commit -a`

It will open up a editor window and you can add comments and choose files you want to upload. Then,

`git push origin master`

Or if you have only one brand, simply type:

 `git push`

With these three lines of commands, you should be able to upload your change to the server. If you want to make sure you have committed everything, type:

`git status`

and see what is missing. To check the different version between your local files and ones on the github, type

`git diff`

#Update from repo

If you have two more people working on the same repo, or you have been working the repo in two different computers, you want to make sure your local copy is up to dated. Type:

  `git fetch origin master`

  `git merge origin master`

Or simply use one line:

  `git pull origin master`

If you have only one branch, just type `git pull`

If you want to checkout the update sfrom the main repo (the one you fork), set up the remote-url first, like:

`  git remote add upstream git@githup.com:JeffersonLab/XGT2`

Now fetch the changes:

`  git pull upstream master`

For more details please read:

  https://help.github.com/articles/syncing-a-fork/

#Request a merge:
OK, now you have done all your work, committed all changes on your own repo, and you would like to share with others. It is accomplished by "Pull Request", which means that you notice the administrator of the main repo that you have an important update to share. It can be done like:

Go to the webpate on your repo, e.g:

  https://github.com/USERNAME/XGT2

Then on the right panel, you should see an item "Pull Request". Follow the instruction to submit the request. The admin (which should be Zhihong Ye), will check the change and see whether there is any conflicts, and determine what should be updated to the main repo. (Once approved, I haven't check whether other people will be noticed about the change or not. But you should receive an mail if you "watch" and "star" the main repo).

See more detailed instruction:

  https://help.github.com/articles/be-social/

  https://help.github.com/articles/using-pull-requests/

#Ignore List
If you are a lazy guys like me and keep using "git add *", you can setup a ignore list to ignore some files, like creating a file in your gihup main directory, like .gitignore, which have the following contents:

     ` ## Core latex/pdflatex auxiliary files:`

     `*.aux`

     `*.lof`

     `*.log`

     `*.lot`

     `*.fls`

     `*.out`

     `*.toc`

And tell the git about this list:
 ` git config --global core.excludesfile ./GIT_DIRECTORY/.gitignore_global`