Integrating git, github, and Android Studio has been a major challenge. Aside from endless unexplained configuration nuances and conflicts, the initial checkout, as well as the initial share. Both present problems.

* [Sharing to GitHub](https://github.com/sahar55555/DiscountApp/wiki/Version-control-issues#sharing-to-github)
* [Importing from GitHub](https://github.com/sahar55555/DiscountApp/wiki/Version-control-issues/_edit#importing-from-github)

##Sharing to GitHub.

Apparently, the best way to share is (from [Android Studio Git Tutorial](http://javapapers.com/android/android-studio-git-tutorial/)):
![Menu listing for Enabling integration](https://raw.githubusercontent.com/sahar55555/DiscountApp/master/help/Enable%20VCS%20integration.png)

As it says in the link, you then Go to “**VCS –> Import into Version Control –> Share Project on GitHub**” You are then prompted for Github account information. You must then "**Add,**" "**Commit,**" and "**Push.**"

## Importing from GitHub.
Connecting is no problem: from Android Studio's start screen, you select "Check out project from version control." But then Studio fails to open the project.

### Error Loading Project
Specifically, these files are missing:
* ProjectName.iml
* app/app.iml

![Error Loading Project](https://raw.githubusercontent.com/sahar55555/DiscountApp/1f7c19d7faae4aa3c4470b47633e11a96505ec0f/help/Error%20Loading%20Project.png)

**DON'T remove them.** This means the build system will no longer include these files, even though they are required to specify a build target for the module "app." **Keep all** and read below to get Android Studio to create them for you.

Apparently these files are local and were skipped by Android Studio's default .gitignore. But Studio cannot load a module without one. So, restart Studio, this time "**Import Project (Eclipse ADT, Gradle, etc.)**" and Studio will undertake an initialization process that involves the creation of those files.

### Unregistered VCS root.
You will get a warning saying the root is unregistered, meaning that Studio sees a git repository there but wasn't told about it _(even though we just cloned from github!?!?)_.

![Unregistered VCS root](https://raw.githubusercontent.com/sahar55555/DiscountApp/1f7c19d7faae4aa3c4470b47633e11a96505ec0f/help/Unregistered%20VCS%20root%20detected.png)

Click on **Configure**, which takes you to a screen with the offending directory. You can select it, and **click the + sign to add it**. Then **click "apply."**