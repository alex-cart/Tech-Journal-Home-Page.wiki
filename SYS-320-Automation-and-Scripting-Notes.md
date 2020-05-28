# Uploading to GIT
+ Open GIT bash
+ Go to your "PowerShell" folder (or create one under ~\powershell\)
  + Make your working directory, `mkdir -p ~/powershell/week{1,2,3,4,5,6}/{homework,classwork}`
  + `cd ~/powershell/`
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

# Useful Commands
+ `cmd | sort-object`
  + sorts output of `cmd` alphabetically 
+ `cmd | where {...}`
  + kinda like grep, but it gets entries from cmd that follow the criteria in `where {}`
  + ex. `Get-Service | where { $_.Status -ilike "running" }`
  + ex. `Get-WMIObject -list | where { $_.Name -ilike "Win32_*" }`
    + in this example, we can include * in the string to specify that there can be more characters following
+ `cmd | Export-Csv -Path \path\to\output\file.csv -NoTypeInformation`
  + exports output of cmd to output file.csv
+ `Get-Help cmd`
  + get the help/man page for the cmd
  + `Get-Help cmd -Examples` -- some example usages
  + `Get-Help cmd -Details` -- details for each flag
  + `Get-Help cmd -Online` -- searches online for result
  + `Update-Help` -- updates the help pages

## Regex (regular expressions)
+ `"*"`
  + All characters possible
+ `"[a-z]"`
  + All characters A-Z (non-case sensitive?)
+ 