Create the branch on your local machine and switch in this branch :  
`$ git checkout -b [name_of_your_new_branch]`  
  
Push the branch on github :  
`$ git push origin [name_of_your_new_branch]` 

Push all tags  
`git push --tags` 
  
Create tag  
`$ git tag -a [tag_name] [commit_id] -m '[description]' `

Delete tag  
`$ git tag -d [tag_name]`

Share tag to remote  
`$ git push origin [tag_name]`  

Delete remote tag  
`git push --delete origin [tag_name]`

Show short commit id  
`$ git rev-parse --short HEAD`  

Show tag  
`$ git describe --tags --always HEAD`  

shortcut  
`git config --global alias.co checkout`     
`git config --global alias.ci commit`  
`git config --global alias.st status
git config --global alias.br branch
git config --global alias.hist 'log --pretty=format:"%h %ad | %s%d [%an]" --graph --date=short'
git config --global alias.type 'cat-file -t'
git config --global alias.dump 'cat-file -p'`