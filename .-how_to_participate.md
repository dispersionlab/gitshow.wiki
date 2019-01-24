
**TL;DR**
We'll be co-creating, performing, and composing for audio/visual/audiovisual instruments on a regular basis. All work is done publicly and is open source via github. 

## The structure of participation
The process of this project is one of cycles, each spanning days or weeks as determined in advance. The first cycle involves the following:

One repository is created per each artist participant, in which they will create an instrument in max/msp, compose a text-based score for it, and record it. They must commit a **working version** of the instrument to the repository before the end of the phase, and inform me of the [commit hash that points to this specific version](https://github.com/dispersionlab/welcome/wiki/some-git-ref-pertinent-to-this-project). 

At the end of the cycle, those who can be present will get together in the Dispersion Lab to improvise together, using our instruments. Shortly after, write-privileges to each repository will be reassigned to another participant. Each cycle from this point on look like this:

1. Re-assigned to new repository. 
2. Listen to the recording from the previous repo assignee(s)
3. Open the maxpatch and the composition score, and take it from there (i.e. play it, modify the score, modify the patch, make new recordings with it, etc). note *it is a good idea to commit changes early and often using git* 
4. When you have a working version of your changes to the maxpatch and are satisfied with your score and recording, commit if not already, and note the commit hash.
5. Reply to [this thread here](https://github.com/dispersionlab/welcome/issues/1), and include the following in the message:
- Commit hash
- Name of instrument
- Score Title
- Recording Title

6. As many as can make it, we'll meet the first Thursday after the cycle's end and have an improv session.

7. Michael will reassign the repositories.

8. The cycle begins again! 

*note* Feel welcome to go back into the version history of the instrument! You can get a list of other 'final' or experimental versions via the command line using
```shell
git tag -n9
```
Then view info about a particular tag using 
```shell
git show <tag>
```


#### What [Michael Palumbo](http://github.com/michaelpalumbo) will be up to:

Participating in the same capacity as each of you, plus: 

Between each phase, I will experiment with ways to determine which repository is assigned to which participant, and will document each process in a github issue thread. 

Organizing jam sessions and looking into opportunities for public performance

Research, studying the interactions in the repo, writing about it 

