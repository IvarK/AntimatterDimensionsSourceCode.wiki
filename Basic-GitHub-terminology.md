Courtesy of Kajfik, here's a basic GitHub rundown w/ probably more information than you'll need for modding:

> **Repository** is the whole GitHub project with all of its components.
> 
> **Branch** is all of the code of the project. The most important branch is the master branch which has all of the live code that's used when you visit the project's website.
> Now it's really bad to change code in the master branch because you can screw something up and it would affect all of the users. That's why we have secondary branches. You create a secondary branch when you basically copy all of the code from the master branch into a local copy. Then you make changes in your secondary branch so it doesn't affect the master branch if you screw something up. Once you are sure you have everything fixed and ready to go you can create a
> 
> **Pull Request** which means that you request to pull the changes from your secondary branch into the master branch. Once you submit a PR you can also request a review of the code. After a successful review (and a couple of complaints from Razen) your secondary branch is merged into the master branch and the changes appear on the live version.
> 
> You can (and should) submit **an issue** which is basically a bug report but it's better to have all of the bug reports documented in one place than to write a bug report here on Discord where it's easily forgotten.
Additionally:

A **fork** is what you do to get your own personal copy of the code. you can do this from the GitHub page in the top-left where it says fork. go ahead and do this to get your own copy that you can add to put your modification out there, or if you're making a PR to the main game with an improvement.

A **commit** is what you do when you want to put your code on GitHub. generally, I recommend using GitHub desktop for all of this which makes it easier -- see GH desktop guide (coming soon)