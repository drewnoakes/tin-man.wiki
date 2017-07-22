# TinMan with MonoDevelop on Ubuntu

[Mono](http://www.mono-project.com) is _an open source, cross-platform, implementation of C# and the CLR that is binary compatible with Microsoft .NET_.

[MonoDevelop](http://monodevelop.com/) on the other hand is _an open Source C# and .NET development environment for Linux, Windows, and Mac OS X_.

The machines used in most RoboCup competitions are based on the Ubuntu distribution of Linux.  This page shows how to develop a RoboCup agent using TinMan and C# on MonoDevelop on Ubuntu 14.04 LTS, though it works in versions as early at 10.04 LTS.

![TinMan in MonoDevelop on Linux](img/tin-man-monodevelop-window.png)

# Installation

## Preparation

* Ensure that your Internet is connected and working.
* Go to _System>Administration>Update Manager_.  Press "Check" to check for updates to the system and it software and "Install Updates", if any. Press "Close" when finished.
* Go to _System>Administration>Software Source_.  Ensure that "Canonical-supported Open Source software (main)" and "Community-maintained Open Source software (universe)" are checked and "Server for United States" is selected from the drop-down menu for "Download from:", in the first, "Ubuntu Software" tab. Press "Close" when finished.

## Installing Mono & MonoDevelop

Via the command line:

```bash
sudo apt-get install monodevelop
```

Alternatively:

* Go to _Applications>Ubuntu Software Center_
* Type `MonoDevelop` in the search bar near the top-right corner of the window
* Click the _Install_ button when you see the MonoDevelop application in the list below

This will install MonoDevelop as well as the Mono framework.

## Running MonoDevelop

* Go to _Applications>Programming>MonoDevelop_
* The IDE opens with a welcome page and a "HelloWorld" project
* Press <kbd>F5</kbd> to compile and run the project
* Notice the text `Hello World` in the _Application Output_ panel at the bottom of the IDE
* Go to _File>Close Solution_ to close the HelloWorld project

## Creating a TinMan project

Note that at this stage MonoDevelop is only installed with support for C# and VB.NET. We shall use C# in this tutorial, though most of the steps are identical for other languages.

* Download the latest version of TinMan from [Google Code](http://code.google.com/p/tin-man/downloads/list)
* Make a directory for your project somewhere on your hard drive
* Unzip the TinMan ZIP file to the folder you just created, perhaps in a `lib` subfolder.  You should have both `TinMan.dll` (library) and `TinMan.xml` (documentation) files.
* In MonoDevelop, go to _File>New>Solution_
* Select _C#_ and _Console Project_
* Give your project a name and specify the folder you created above, perhaps in a `src` subfolder, and press "Forward"
* Leave all items unchecked in the next dialog and press "OK"

MonoDevelop is now displaying your project.  It has created a `Main.cs` file with the same Hello World program that we saw earlier.  You can run it again (press F5) just to make sure it's still working if you like.

You must reference the TinMan library from your project:

* Go to the "Solution" panel (in a tab on the left hand side of the IDE by default)
* Right-click "References" within your project
* Select "Edit References" from the menu
* Scroll down the assembly list and check `System.Core`
* Go to the ".NET Assembly" tab
* Navigate to the `TinMan.dll` file you downloaded earlier, select it and press "Add"

Your project's references should look like this:

![Project References](img/tin-man-monodevelop-solution-references.png)

Congratulations, you're now ready to start coding your agent! Return to the [GettingStarted](GettingStarted#Your_First_Agent) page for some sample agent code to get started with.

# Shortcut Keys

* <kbd>F5</kbd> compile and run your agent
* <kbd>Shift</kbd> + <kbd>F5</kbd> stop your program

_Many thanks to Osama Khan of Karachi Koalas for his help in putting together this guide!_
