In Addition to provide a detailed description of an issue you should provide a MegaMol project file (mmprj).
These issues should be uploaded to the [issue branch](https://github.com/UniStuttgart-VISUS/megamol-dev/tree/issues) of the MegaMol repository.
The name of the MegaMol project file has to be the string `issue` plus the number of the actual created issue, e.g. `issue30.mmprj`.
Here we show a step-by-step instruction of how to work with issues and the issue branch.  

This tutorial assumes that the MegaMol-dev repository is added as the `upstream` remote in git.

## Putting issues into the issue branch

1. Check out the issue branch

        git fetch upstream
        git checkout --track upstream/issues

2. Upload your issue

        cp <somepath>/issue10.mmprj issues/
        git add issues/issue10.mmprj
        git commit -m "added issue 10"
        git push upstream issues:issues

## Pull issue project files into your MegaMol working branch
If you want to test any issue from the issue branch with your most recent MegaMol build you can simply checkout the issue files as follows.

1. Check out the issue branch (if not done before)

        git fetch upstream
        git checkout --track upstream/issues

2. Make sure you are in your MegaMol workin branch

       git checkout your_working_branch

3. Copy issue files into your branch

        git checkout issues -- issues/issue* && git rm --cached issues/issue*

The `git rm --cached` ensures that the issue files are not added to a possible future commit inside your MegaMol working branch.

