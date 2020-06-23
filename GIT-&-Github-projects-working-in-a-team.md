## Working together with GIT
For the Meesterproef-1920 I chose to work in a team together with [Leroy](https://github.com/SqueezyDough) this was the first time I got to work together on a project in the same repository.
So we had to make some rules before we started working on the project, we first started with setting up the repository by enabling issues and adding a project board to it.
We needed this so we can track what bugs, features or documentation work still has to be done and if there is any work that has to be checked.

## Project board
The project board consisted of 4 steps.

* To do (all issues that still need to be done)
* In progress (issues that are currently being worked on)
* In review (issues that need to be reviewed before being merged with master)
* Done (issues that have been review and merged with master)

After making the board we had to populate it with issues, we always made sure to do the following things when creating an issue.

* Lable the issue (question, bug, documentation, research & wontfix)
* Assign a person to the issue (Damian or Leroy)
* Write a concise header that captures the core of the issue
* Write a description that captures the whole scope of the issue

<details>
<summary>Issue example</summary>

![issue](https://user-images.githubusercontent.com/19706066/85387076-ac385d00-b544-11ea-802a-0a0355fc63db.png)
</details>

So now we had a repository with a project board populated with issues/todo's we knew we had to fix during the first week, now it was time to start doing some work.

<details>
<summary>Project board</summary>

![projectboard](https://user-images.githubusercontent.com/19706066/85387096-b22e3e00-b544-11ea-81db-1d0c16a7e653.png)
</details>

## How to do work
The first thing we had to make sure we always did was working on a different branch from each other, you don't want to get any conflicts while coding and make the other persons life a living hell.
We decided that it was best to make branches based on components, we did this because the naming would be clear and you would always know what kind of code is living on the branch.

We also made sure to write commits that explain exactly what has been changed or added, we also tried to commit as often as possible so the reviewing of the code would be more easy to do.
Having to review a giant bulk of code in 1 go is time consuming and can cause more trouble than it will do good.

<details>
<summary>Commit example</summary>

![commit](https://user-images.githubusercontent.com/19706066/85387176-cbcf8580-b544-11ea-882b-13e66abea696.png)
</details>

## How to get your work onto the repository
So now you have written good commits and have pushed all your work to the repository and are 100% sure that the issue has been fixed, what to do now?
Create a pull request from the repository you have worked on to the master and let the person you are working with know that you made a pull request he/she needs to review.
First thing you should do as a reviewer is checking if all the code has been written in the correct syntax, after that its best to checkout into the branch that wants to be merged locally and pull the changes, then test if everything is still working as it should.
Then if there are any merge conflicts resolve them and merge the changes with master, after the successful merge you can put the issue into done and close it.

<details>
<summary>Pull requests</summary>

![pullrequests](https://user-images.githubusercontent.com/19706066/85387323-f8839d00-b544-11ea-844f-2191f1d3592d.png)
</details>

## Conclusion
Working together on a project with Github and GIT is really nice if you make some clear rules on how to work together. If you set up the repository
like we did working together would be no problem as long as everyone in the project follows the rules and writes good commits, works on branches and writes good issues.
This was the first time working in a team, and I really liked it I got way more work done and we managed to build a really nice application during the 5 week period we had.
This project also prepared me for my internship where I will have to work in teams on Github, so now I know what to do and how to work.
