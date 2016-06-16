Welcome to the wateRuse wiki!

Below are some instructions on how to set up GitHub and RStudio on your computer so you can use this package.


These instructions take place after reading and completing these instructions:

[Setting Up RStudio](https://docs.google.com/a/doi.gov/presentation/d/1DX6BYbQ0bR8Oq6jAiAnIv5SKVsRaz3jhBGfLcq0Bp28/edit?usp=sharing)

[Helpful tips and instructions on installing R ](http://usgs-r.github.io/introR/2015/01/14/00-Before-The-Workshop/)

This website has helpful tips and instruction on installing packages and training in how to use R:

[Helpful tips and instructions on installing R](http://usgs-r.github.io/introR/2015/01/14/00-Before-The-Workshop/)


Open R Studio

Start a new project  File -> New Project

Use Version Control (third option)

Chose GIT

For repository URL, paste your personal fork url from GIT HUB

Project Directory Name seems to self populate

Create project as subdirectory of: (Chose a spot to work)

![](https://cloud.githubusercontent.com/assets/18489683/15687646/d4eb029a-2743-11e6-9d40-dafdc68b4614.png)
 
(*While trying to set up a subdirectory on the gov-furnished Tablet working via SecurePulse, 
I was unable to set this up to our server and instead had to work locally for Git to install properly.*)

Hit Create Project (this clones the repository/your personal fork)

Go to Git Tab

Go to Blue Gear Box and go to Shell

Type ```git remote add upstream``` [link to main usgs WateRuse repository]

![](https://cloud.githubusercontent.com/assets/18489683/16135480/e4797952-33f1-11e6-8c67-5baa6622b23d.JPG) 

(*when pasting in GitBash/Shell, ctrl copy and ctrl paste don’t work.  Instead when pasting, hover cursor over title bar in area next to MING…/wateRuse, right click, go to Edit and select paste.*)

Then type ```git config –l```  to see if it worked:

(note that is minus ell, lowercase L)

![](https://cloud.githubusercontent.com/assets/18489683/16135596/a7aefdfc-33f2-11e6-9df7-73369dd24338.JPG)
 

This is good!  

In shell type
```Git pull upstream master ```
to get any new changes
 

If your branch is ahead after you have pulled down changes from the master,  push branch to your GITHUB repository fork using the Green Push Up arrow in the Git Console.
 
![](https://cloud.githubusercontent.com/assets/18489683/16136129/02358874-33f6-11e6-8543-6cab7cb315c6.JPG)

Helpful hints

If you want to see your versions type ```Git branch –v```

Look at ```git config -l``` 
Your remote origin should be your personal remote repository, your remote upstream should be the USGS-R repository. If either of them aren't there, use ```git remote add``` ... to add. or ```git remote remove``` ... then ```git remote add``` ... to straighten things out.

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Now go to the Files tab (lower right quadrant)

Click on timeseries.R in the R folder of wateRuse.

Hit Ctrl-Run to run through commands.  You may need to load wUseSample (in data folder) and function subset_wuse

If you click on the data files, they load ie wUseSample, and you will see it pop up in your Global Environment tab (top right quadrant) under data.  Double clicking will open dataset in window top left quadrant.

For the functions in R folder, click on them to open and then Ctrl-Run to run/load function.

Also need to add subset_wuse in functions in global environment, select and Ctrl-Run.

Go back to the timeseries.R function- hit build tab and do a build and reload and then re-run by Ctrl-Run to run the function.


Important to note: Every time you open R Studio, open Shell in Git and type ```git pull upstream master``` to insure you are using the latest version and also it’s a good idea to update your packages pretty often.

If you pull down changes when you go a ```git pull upstream master```, then you have to update your personal repository/fork on GitHub. To do this, hit pull button on Git tab and then push button.  You can then check your fork on GitHub to make sure you are current.


![](https://cloud.githubusercontent.com/assets/18489683/16136129/02358874-33f6-11e6-8543-6cab7cb315c6.JPG)


^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In running the functions, you often need to install packages.  Here are good packages to install:

readxl, shiny, shinydashboard, DT

Try timeseries.R again—build and reload and CTRL-Run to run.  If you get an error message that it cannot find certain packages (ie –gather or ggplot, go into your package library and click the box next to tidyr (where –gather comes from) and/or ggplot2 to reload them into your console library.  Build and reload and rerun (CTRL-Run).

Other good packages to install:

gsplot, reshape, roxygen2, rmarkdown, scales, whisker, wateRuse, devtools, testthat, knitr, markdown, leaflet, maptools, rtools (though I couldn’t get this one to install, even though RTool software was loaded on my machine).


If you followed Laura and Emily’s instructions above you have already loaded: "dplyr","dataRetrieval","ggplot2","tidyr","RColorBrewer","EGRET"

And these USGS packages: 

"gsIntroR","smwrBase","smwrGraphs"

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

When you are working on code, you need to build and reload and check.  You can fix errors using bug and debug functions in console.

Underscore (_) for function names and dots (.) for variable names

To load your function shift+ctrl+ l (lowercase ell)

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^


Once you have something you want to share with group/changes you have made/a new function or code you have created, go to git console, click commit, make some notes about what you did and hit commit.  Then push to GitHub, go to GitHub create a pull request and add some more information and do a pull request.  Run travis to check your code and wait for merge to be performed or suggestions on what needs fixing.  


When merge has occurred, you need to ```git pull upstream master``` back in R Studio to resync your local versions.  Then push them to your fork on GitHub (green arrow in Git console).

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Vignettes and Markdown (language for formatting documentation)

```Devtools:: build_vignettes``` *if someone has changed code and you want it updated in vignette

Run tests on packages.  Ctrl-Shift-t runs tests

Use pull request to test graphics visually

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To reset your local files to the upstream do this in git shell: (an ominous warning though- this will cause you to lose any changes you have made so you won't be able to commit them, you will instead lose them)  

"Be careful with it though!!!!!! Should always be a last resort."  -Laura D.

``` 
git reset --hard upstream/master  
git push origin master --force 

```