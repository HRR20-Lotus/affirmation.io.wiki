Note: replace “feature-branch” with specific feature you’re working on.

1. Fork the repo, then clone repo from your own Github account onto your local system.
2. In your terminal, run: git remote add upstream http://github.com/HRR20-Lotus/affirmation.io.git
3. Every time you make a new set of changes, make sure your local master branch is in-sync with HRR20-Lotus master branch:
    * In your terminal, run: git pull --rebase upstream master
4. Make new branches for editing. 
    * Note - ONLY MAKE EDITS IN FEATURE BRANCH! Never make edits in master branch!
        * i.e. “feature-branch” will hold changes.
    * In your terminal, run: git checkout -b feature-branch
    * Make edits/commit frequently.
    * Note - If you have to rebase master in the middle of a feature edit:
        * Go to your master branch and run: git pull --rebase upstream master
        * Go back to your feature branch and type: git rebase master
        * Now your feature branch should have the new features you added and the latest rebase of master.
5. When pushing:
    * Make sure your local branch is up to date:
    * Reminder - In your terminal, run: 
        * git checkout master
        * git pull --rebase upstream master
    * Then in your terminal, run: git push origin feature-branch (to create feature branch on origin and push changes to it)
6. For Scrum Leaders:
    * Use GitHub web interface to submit a pull request.
    * Someone reviews code and considers if it's ready to be merged into HRR20-Lotus’ master.
    * Scrum leaders push to deploy, run: git push heroku master

**Note: Always leave local master as an up-to-date copy of organization master.**