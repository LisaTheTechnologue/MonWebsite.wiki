Welcome to the MonWebsite wiki!
# Upload to Git Hub from local file
I create the files and folders in Visual Studio 2017.
_You may want to delete the *.sln file since it is not useful_
1. Open Command Prompt
2. Change into the directory where your source code is located in the command prompt. Command may use: "cd" (recommend, located in desktop)
3. create a new repository in this directory "git init". This will say "Initialized empty git repository in ....git" (... is the path). 
4. Now you need to tell git about your files by adding them to your repository. adding to the git folder : "git add <filename or "."(all)>"
5. commit your changes so git can track them : 'git commit -m "your message" '
The above steps is what you would do even if you were not using github. They are the normal steps to start a git repository. Remember that git is distributed (decentralized), means you don't need to have a "central server" (or even a network connection), to use git.
6. you want to push the changes to your git repository hosted with github. To you this by telling git to add a remote location, and you do that with this command:
<git remote add origin https://github.com/yourusername/your-repo-name.git>
7. git now knows about your remote repository. You can then tell it to push (which is "upload") your commited files:
<git push -u origin master>

Resources: <https://stackoverflow.com/questions/12799719/how-to-upload-a-project-to-github>