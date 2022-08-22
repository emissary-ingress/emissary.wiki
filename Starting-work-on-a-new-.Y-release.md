1. Be on the branch (`release/vX.Y` or `master`) of the previous release.
2. Run `./releng/prepare-y-bump`; this will create a commit, create some branches, and create some tags; eventually printing something like:
   ```
   ======================================================================

   All done!
   Look over the commit that has been made locally;
   when you are ready, run the following command to push it:
   
       git push origin release/v2.4 v2.4.0-dev chart/v7.5.0-dev

   ```
3. Look over the commit and branches and tags that it made (you, as a human, are taking responsibility for them!)
4. Run that `git push` command that the script told you to run.

That will have either created a new `release/vX.Y` for your new version, or updated `master` for your new version.  You can now work on your new version!