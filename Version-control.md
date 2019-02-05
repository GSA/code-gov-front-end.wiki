We have 3 main branches that are never deleted:
* master: is always deployable
* federalist-prod: contains changes prepped for release
* federalist-stag: used for testing and review of new features

To work on something new, create a descriptively named feature branch off of master (ie: sc_update-open-tasks where the first 2 letters are your initials or 138_fix-open-tasks where the number prefix is the issue number for this fix).   
Commit to that branch locally and regularly push your work to the same named branch on GitHub.  
When you are ready for review or need feedback, open a pull request and add the code-gov-dev-team as a Reviewer.  
After someone has reviewed/approved your pull request, you can merge it into master and follow the Deployment guidelines.  
Once it is merged into master, delete the feature branch.  
