# Create a Bash configuration file (`bashrc`)

In Git Bash, make sure you're in your home directory. You will be by default, but you can double-check with the "print working directory" command: `pwd`

```shell
$ pwd
```

You should be in C:\Users\yourusername. If not, you can switch to that directory with the `cd` command, passing in the directory you want to switch to. You can always use a tilde (~) as a shortcut for your home directory.

```shell
$ cd ~
```

Create a directory/folder called .ssh (yes, the `.` is part of the name)

```shell
$ mkdir .ssh
```

Now we need to create a couple of configuration files. Open Atom and create a new file. Paste in the following contents:

```
#!/bin/bash
eval `ssh-agent -s`
ssh-add
```

Save the file to your home directory (C:\Users\yourusername) and name it `.bashrc` (notice the dot at the beginning).

![Save .bashrc to your home directory.](http://davestrus.com/images/bashrc.png)

# Create an SSH configuration file

Create another new file with the following contents:

```
ForwardAgent yes
```

Save the file to your .ssh directory (C:\Users\yourusername\.ssh), and name it `config` (with no file extension).

![Save config to your .ssh directory](http://davestrus.com/images/ssh-config.png)

With these two files, we can be sure that Bash will use our key properly once we've generated it. In order for our `.bashrc` file to be loaded, however, we need to restart Git Bash. Do that now.

Type the following command to generate your SSH key, substituting the same email address you used for Git earlier:

```shell
$ ssh-keygen -t rsa -C "youremail@example.com"
```

It should prompt you for a file name. You can just hit 'enter' to accept the default.

It will then prompt you for a password. You can just hit 'enter' (twice) to not set a passphrase. That compromises your key should anyone gain access to your laptop, but it may be simpler for the sake of this course. It's much safer to use a passphrase when generating a key when you truly want to maximize security.

If all is well, you should see that your identification and your public key have been saved to `.ssh/id_rsa` and `.ssh/id_rsa.pub` respectively.

You'll test your new key shortly, but first you'll need to create a GitHub account and add your public key to the account.

### [[Next: GitHub|06 GitHub]]