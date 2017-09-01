This is a step-by-step tutorial for including old-styled SVN repository plugins into the new GitHub + CMake framework.

1. Clone SVN repository to local device

       git svn clone https://svn.vis.uni-stuttgart.de/some_repo/some_branch some_repo

2. Change directory to the local MegaMol clone

       cd <somepath>/megamol-dev

3. Include the new plugin clone as remote

       git remote add some_repo <path_to_plugin>/some_repo

4. Pull the plugin repository content in a new branch

       git fetch some_repo
       git checkout -b some_repo_files some_repo/master

5. Sort content and delete the Visual Studio files and Perl scripts.

6. Put the sorted content into the `plugins` directory

       mkdir plugins
       mkdir plugins/some_repo
       git mv -k * plugins/some_repo

7. Commit changes

8. Create a new branch originating from `master-dev`

       git checkout -b some_repo_plugin master-dev

9. Merge the branches

       git merge some_repo_files --allow-unrelated-histories --no-commit

10. Get your plugin to work with the rest of MegaMol by editing the `CMakeLists.txt` file (Hint: you can use the `CMakeLists.txt` file from the templace directory as base)

11. Commit the working plugin (don't forget any files)

12. Push the commit to your fork of the MegaMol-dev repository

        git push origin some_repo_plugin:some_repo_plugin

13. Create a pull request inside the GitHub web interface and add the corresponding labels

