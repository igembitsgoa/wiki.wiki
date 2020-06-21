Now that we have the repo cloned on your local machine,we'll look at how it can be edited and pushed back online.

You can go ahead and edit something. Open `src/pages/Sample1.pug` and change something. Anything.
(But just something that is part of the text - don't touch the tags.)

You'll notice that the Git panel in your programming editor will state that something has been changed.

Git keeps track of all the changes you make, but it doesn't track history unless you explicitly tell it to. 

For example, if my page is at state A, and I make three changes, resulting in states B, C and D, then Git will finally tell me that my page went from stage A to stage D, skipping everything in between.

To keep track of these changes, we `add` the pages to Git so that Git knows we're changing them, and then we `commit` those changes, so that Git can save that point in the history, for you to return to it, if desired.

> The following steps can also be performed using Git integration in your text editor. That might be more convenient in some cases. I'm describing command line options only, because it's just easier that way in the guide. 

So let's do that. Make sure you're in the root directory of the wiki repo (`.../wiki/`). This can be seen alongside the prompt in the command line. If not, move using `cd`. Help available [here](https://www.howtoforge.com/linux-cd-command/).


Now enter the following: 
```
git add .
```
This tells git to add everything in the current directory to the Staging Area of Git. 

Now that changes have been added, you want to commit them in the following way:
```
git commit -m "A descriptive commit message goes here"
```
Changes can be committed only once they have been added, and commits **must** have a descriptive commit message, passed in by using the `-m` flag. 

Take a look at the log to see your latest commit:
```
git log --oneline --graph --decorate
```

And now push this commit to your fork:
```
git push
```
---
Up next: [Making a Pull Request](https://github.com/igembitsgoa/wiki/wiki/Making-a-Pull-Request)