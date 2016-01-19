Create the branch on your local machine and switch in this branch :  
`$ git checkout -b [name_of_your_new_branch]`  
  
Push the branch on github :  
`$ git push origin [name_of_your_new_branch]`  
  
Create tag  
`$ git tag -a [name_of_tag] [commit_id] -m '[description]' `

Share tag to remote  
`$ git push origin [tagname]`  

Show short commit id  
`$ git rev-parse --short HEAD`  

Show tag  
`$ git describe`  

