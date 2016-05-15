Integrating git, github, and Android Studio has been a major challenge. Aside from endless unexplained configuration nuances and conflicts, the initial checkout, as well as the initial share, both present problems.

##Sharing to GitHub.

Apparently, the best way to share is (from [Android Studio Git Tutorial](http://javapapers.com/android/android-studio-git-tutorial/)):
![Menu listing for Enabling integration](https://raw.githubusercontent.com/sahar55555/DiscountApp/master/help/Enable%20VCS%20integration.png)

As it says in the link, you then Go to “**VCS –> Import into Version Control –> Share Project on GitHub**” You are then prompted for Github account information. You must then "**Add,**" "**Commit,**" and "**Push.**"

## Importing from GitHub.
Connecting is no problem: from Android Studio's start screen, you select "Check out project from version control." But then Studio fails to open the project. Specifically, these files are missing:
* ProjectName.iml
* app/app.iml

Apparently these files are local and were skipped by Android Studio's default .gitignore. But Studio cannot load a module without one. So, restart Studio, this time "**Import Project (Eclipse ADT, Gradle, etc.)**" and Studio will undertake an initialization process that involves the creation of those files.