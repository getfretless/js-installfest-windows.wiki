# Create a free GitHub account

GitHub is a service for storing your code in the cloud. It's wonderful for collaboration.

[Sign up for GitHub](https://github.com) using the same email address you used when creating your SSH key and your Git configuration.

![Sign up for GitHub with your email address](http://davestrus.com/images/github-01-signup.png)

On the next screen, you'll see information about GitHub's free and paid plans. To finish creating a free account, just hit the green "Finish sign up" button.

![Hit the green "Finish sign up" button.](http://davestrus.com/images/github-02-free.png)

# Add your public key to your GitHub account

To send and receive code between your laptop and GitHub securely, you'll need to add your public SSH key to your GitHub account. **Never copy your private key to another machine unless you are absolutely sure what you're doing.**

Open `~/.ssh/id_rsa.pub` in Atom, and copy its contents to the clipboard.

![Copy your public key to the clipboard](http://davestrus.com/images/atom-public-key.png)

Now go to GitHub settings to add your public key to your account.

![Click the settings icon in the upper-right of your GitHub page](http://davestrus.com/images/github-03-settings.png)

Choose "SSH Keys" from the left menu, then click "Add SSH key" on the right.

![Click the button to add an SSH key to your account](http://davestrus.com/images/github-05-add-key.png)

Give your SSH Key a name (something to identify the machine on which the key was generated, such as "Windows 8.1 laptop"), and then paste in the contents that you copied from Atom.

![Paste in the contents of your public key](http://davestrus.com/images/github-06-key-details.png)

# Test your SSH key with your GitHub account

Restart Git Bash, and type the following command:

```shell
$ ssh -T git@github.com
```

If all is well, you should see a message like this:

```shell
You've successfully authenticated, but GitHub does not provide shell access.
```

If you see that message, you're in good shape!
