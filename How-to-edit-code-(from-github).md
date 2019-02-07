Since we are all working on the same repository we need to know how to make changes and update the scripts in a way where we aren't stumbling over each other. 

To help I made a Project page: https://github.com/HBClab/RestingState/projects/1, to organize who is working on what code. There is a TODO column, In Progress column, Testing column, Done Column, and "Made Obsolete" column.

In the TODO column are most the scripts, and if you would like to start working on one, drag the script to the In Progress Column and write your name next to the script (See the project page for examples). 
  
Before you start working on the code, you need to either fork the project to your own github or update your fork so it is on the same level as master.

1) On your forked repository page you will want to select "New pull request", [see here](http://i.imgur.com/X1WvVG6.png)

2) Set up the repositories to compare the repositories, where the base fork is your repository, and the head fork is the HBClab repository, [see here](http://i.imgur.com/enKO1Iu.png)
note: if what you see is in the image, then you're good to go, otherwise you will create a pull request and merge it with your repository

3) Now that your code is up to date, you want to get it on your laptap/desktop/machine so you can make changes.
   You can clone/download your code selecting clone or download, [see here](http://imgur.com/a/m2hfC) (I recommend clone)
   I am more accustomed to using the terminal at this point, so I would clone the repository as such:
    
    git clone https://github.com/jdkent/RestingState.git

4) now you make your edits to the file you selected.


5) now on the terminal do this
```
    git add <filename>
    git commit -m <message about what you did>
    git push origin master
```
that last message pushes the changes to your forked repository.

6) Finally, you want to submit a pull request to change the original HBClab repository, You will submit a new pull request, where the HBClab is the basefork and the headfork is your repository. Then I will fold the change into the hbc lab repository