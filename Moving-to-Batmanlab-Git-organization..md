# Transferring a project to batmanlab organization

1. Open the project, in git hub.
2. Go to Settings
3. Keep scrolling down. Go to Danger Zone -> ```Transfer ownership```
4. Click ```Transfer```
5. Provide the following details
* New owner’s GitHub username or organization name: **batmanlab**
* Type the name of the repository to confirm: name of the current project
6. Click ```I understand, transfer this repository```

It will take some time, and after that, the project is moved to the Batmanlab organization. 
* If everything went well your project should be listed [here](https://github.com/batmanlab)
* Your project is no longer visible under your git hub account.

## Update the url in your local git repository.
* Open the local git repository folder in the terminal.
* run ``` git remove -v```
* Note the git remote origin url here is not updated to https://github.com/batmanlab/project-name 
* run ``` git remote set-url origin https://github.com/batmanlab/project-name.git ```

