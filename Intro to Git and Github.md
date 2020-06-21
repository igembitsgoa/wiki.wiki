Since several of us are going to edit this wiki, perhaps even simultaneously, changes need to be tracked in case something goes wrong. This is where Version Control Systems come in.

## Version Control Systems
A VCS is a software used to keep track of changes in a folder. Using a VCS, you can label certain states of the project as you make progress, and come back to them in case there are any mistakes.

## Git and Github
Git is the most popular VCS, among subversion, bazaar and others. Github is an online platform that runs the Git software and allows you to host, share and collaborate on git repositories (git-speak for folder).

## Getting Started with Github
Go to https://github.com and make an account, if not done already. Next, visit [our wiki repo](https://github.com/igembitsgoa/wiki) and browse through it, while reading the previous module on the structure of the wiki.

## Upstream, Forks and Clones
Without getting into a lot of details, I just want to describe how the git structure works. 

```
        -----------------
        |   Upstream    |
        -----------------
               |
               ▼
        -----------------
        |     Fork      |
        -----------------
               |
               ▼
        -----------------
        |    Clone      |
        -----------------
```
**Upstream:** The main wiki repository at https://github.com/igembitsgoa/wiki.

**Fork:** A copy of the wiki in your Github account. While you can't make changes to upstream direcly, you can do whatever you want with your fork. When you think you've completed a task and want it to get merged with upstream, you can send a pull request. More on that to come.

**Clone:** A copy of your fork on your local machine. This is where you'll edit everything. From here, you'll push your changes to your fork on Github, and from there, you'll send a pull request to upstream.

## Forking the Wiki Repo
1. Visit https://github.com/igembitsgoa/wiki.
2. Click on the `Fork` button at the top right to make a copy of this repository in your own Github account.
3. That's it for now! Read on to find out how to edit and submit your changes.

## Installing Git
Please take a look here for installation instructions: https://www.atlassian.com/git/tutorials/install-git

## Cloning your Fork
Now that we have copied the wiki to your Github account, we're going to copy it to your local machine so that you can edit. 
1. Go to your fork of the wiki and click on the green Clone button at the top right. 
2. In the popup, you'll see a URL in the HTTPS section. Click the button next to the URL to copy it.
3. Now come to the command line and enter this command: 
    ```
    git clone <copied URL>
    ```
4. This will download all the code for you to edit. You will have to enter your Github username and password to proceed. You'll see output like the following:

```
❯ git clone https://github.com/ballaneypranav/wiki-1.git                                                    
Cloning into 'wiki-1'...
remote: Enumerating objects: 39, done.
remote: Counting objects: 100% (39/39), done.
remote: Compressing objects: 100% (29/29), done.
remote: Total 767 (delta 10), reused 22 (delta 7), pack-reused 728
Receiving objects: 100% (767/767), 21.96 MiB | 2.79 MiB/s, done.
Resolving deltas: 100% (355/355), done.
```

## Syncing your Fork with Upstream
Before you start working, you want to make sure your fork is up to date with upstream.
Instructions for that are available [here](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork).

This is the command you'll use for that:
```
git remote add upstream https://github.com/igembitsgoa/wiki.git
```
If all goes well, you won't see any output, but you can verify as follows:
```
$ git remote -v     
> origin  https://github.com/ballaneypranav/wiki-1.git (fetch)
> origin  https://github.com/ballaneypranav/wiki-1.git (push)
> upstream        https://github.com/igembitsgoa/wiki.git (fetch)
> upstream        https://github.com/igembitsgoa/wiki.git (push)
```

Now, we sync your clone (local repo) with upstream.
```
git pull upstream master
```
It will show a small summary of changes, if there were any.

And then push the changes to your fork (in your github account).
```
git push
```

## Git Log
If you ever want to see a list of changes made, use the following.
```
git log --oneline --graph --decorate
```
It gives you the log in a nice colored format. `git log` also works but it gives you some more detail which might not be required everytime.

---

Up next: [Structure of a Page](https://github.com/igembitsgoa/wiki/wiki/Structure-of-a-Page)