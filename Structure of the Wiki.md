Head over to [the source code](https://github.com/igembitsgoa/wiki) for the wiki. The repo contains two folders, `src` and `dist`, which stand for source and distribution, respectively.

This wiki is configured in a way to hide away most of the code while editing the content. To make this work, there's some software that operates on the content that we write and turns it into final code that can be uploaded on the iGEM servers. If curious, check out `webpack.config.js` and related files to see how it works. Otherwise it's perfectly fine to ignore everything that is not discussed in this guide.

In the repo, the `src` folder contains editable files, while the `dist` folder contains the final compiled code that will go up on iGEM servers. 

The `src` folder contains two folders where the content resides: `pages` and `assets`. 

`Pages` contains all the pages that will be served on the wiki. 
```pug
pages
    Description.pug
    Design.pug
    Human_Practices.pug
    //- ...
```
The `assets` folder contains images, fonts, etc. some of which will be described in later sections.

Up next: [Intro to Git and Github](https://github.com/igembitsgoa/wiki/wiki/Intro-to-Git-and-Github)


