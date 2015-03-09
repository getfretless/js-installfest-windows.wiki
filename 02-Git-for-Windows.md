# About Git for Windows

Git for Windows provides the fastest way to get started using the Git version control system on Windows. Among other things, the installer includes an application called Git Bash, which emulates a UNIX-style command prompt. We'll make use of Git Bash throughout the setup process.

## [Download Git for Windows](http://msysgit.github.io/)

# Installation

When prompted to select the components to install, we recommend the *Simple context menu* and, for Windows 7 and earlier, the *Quick Launch icon*. Otherwise, the default selections are fine.

![We recommend the "Simple context menu" and, for Windows 7 and earlier, the Quick Launch icon.](http://davestrus.com/images/git-01-components.png)

You'll want to be able to use the `git` command from any folder. The next screen offers three options for setting that up. We recommend the second option: *Use Git from the Windows Command Prompt*.

![Choose "Use Git from the Windows Command Prompt"](http://davestrus.com/images/git-02-path.png)

Next, you'll be offered some choices for how line-breaks should be stored in your code. We recommend the second option, even on Windows: *Checkout as-is, commit Unix-style line endings*.

![Choose "Checkout as-is, commit Unix-style line endings"](http://davestrus.com/images/git-03-newlines.png)

# Testing your installation

Open the newly installed *Git Bash*. We recommend pinning it to the taskbar for the sake of convenience.

Bash will present a command prompt, indicated by `$`. In this guide, we'll include the `$` symbol when indicating commands that you should run in Bash. You should not type these `$` symbols into Bash.

At the prompt, enter the following command to confirm that your Git installation was successful:

```shell
$ git --version
```

You should see something like the following:

```shell
git version 1.9.5.msysgit.0
```

If your version number is slightly different, that's fine. We just want to confirm that Git is available.

# Turn On QuickEdit Mode

Click the icon in the upper-left of your Git Bash window. Choose _Defaults_ from the menu. In the dialog box, turn on the checkbox labeled _QuickEdit Mode_. This will allow you to paste commands into Bash.

# Configuring Git

Next, tell Git what name and email address it should use to sign code that you've authored. Enter the following commands, substituting your actual name and email address:

```shell
$ git config --global user.name "Your Full Name"
$ git config --global user.email "youremailaddress@example.com"
```

### [[Next: NodeJS|03 NodeJS]]