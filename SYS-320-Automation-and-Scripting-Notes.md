# Uploading to GIT
+ Open GIT bash
+ Go to your "PowerShell" folder (or create one under ~\powershell\)
  + Make your working directory, ~\powershell\week{1,6}\{homework, classwork}
  + `cd ~\powershell\`
+ Initialize the git 
  + `git init`
+ Just in case, configure your username and email
  + `git config --global user.name "Alexandra Cartwright"`
  + `git config --global user.email "alexandra.cartwright@mymail.champlain.edu"`
+ Move your files to your \powershell\... folder, then go to that directory
  + `cp ~\Desktop\SYS-320\file.ps1 .\week#\homework`
  + `cd .\week#\homework`
+ "Add" and commit the file to your Git
  + `git add .\file.ps1`
  + `git commit -, "- Here is my commit"`
+ You may need to add origin.
  + `git remote add origin https://alexandra.cartwright@pineapple.champlain.edu/su20-sys320-81-alexandra-cartwright.git`
+ Push it
  + `git push -u origin master`