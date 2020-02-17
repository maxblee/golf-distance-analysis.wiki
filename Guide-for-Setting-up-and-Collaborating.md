
## Table of Contents

- [Prerequisites](#prerequisites)
- [Using `git`](#using-git)
- [Keeping up with our progress](#keeping-up-with-our-progress)

## Prerequisites

For this project, we are going to be collaborating using GitHub. In order to start, you should a) have a GitHub account, and b) should set up the git command-line client. [This guide](https://happygitwithr.com/ssh-keys.html), starting with Chapter 6, looks like it should be very useful in helping you get set up with the command-line client if you haven't already.

Second, I want to use `packrat`, which is a dependency management tool (similar to `pipenv` for Python or `npm` for JavaScript), so we can make sure we're all relying on the same packages and so it can be easy for other people to replicate our work. (As a side note, I haven't done too much in R, so I'm pretty agnostic about the exact dependency management tool we use so long as we use one.)

Install packrat using `install.packages("packrat")`. From there, you should install the dependencies from the root of your repository using `packrat`:

```r
packrat::init()
```

That should cover all of the installation you need to do unless we wind up using JavaScript or Python to run a scraper.

## Using Git

In order to collaborate, I'd like to use the shared repository collaboration model [outlined in this article](https://uoftcoders.github.io/studyGroup/lessons/git/collaboration/lesson/). The basic idea is that we should be working on individual branches in git so we don't write over each other's work or make it hard to reconcile changes different people have made.

The whole guide I linked to should be useful, but the key is to follow the bit in the Basic Shared Repository Workflow section. (**tldr: Create branches any time you add stuff to this project; use `git push origin MyNewBranch` to push those branches onto GitHub (from your local repository), and send a pull request. Don't type `git push origin master`.**)

## Keeping up with our Progress

I'd like to use GitHub to keep track of tasks and make sure we're making progress with our project. The basic idea is we'll use the **Issues** and **Projects** sections of your screen on GitHub to label tasks we have. I've added some labels to help us mark which tasks need to be done immediately and which ones can wait. You should see the descriptions in the Issues tab.

In addition, I've added milestones to mark the three key components of our final project:

- Conducting the analysis
- Presenting our findings (in class)
- Our final paper

Finally, I've created a project board to keep track of our overall progress. These two things work hand in hand. You can either open an issue and connect it to the project from within the issue, or you can add a to-do to a project and open an issue through that. The former might be a bit easier to use, though, since you can add labels to the issue right there.

## Other Notes

As you can see, I used the wiki section for this guide. This should provide us with a centralized location to document our progress and to document general workflow practices.

I've also included general installation instructions in the README; my general thought is that the wiki is for people who will be writing the R code and designing the project, while the README is designed to allow others potentially (e.g. our professor/TA) to replicate our analysis.