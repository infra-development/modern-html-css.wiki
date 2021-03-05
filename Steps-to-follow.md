1. git fetch -v --all 
2. git rebase 
3. git checkout -b dev/MC-37

commit new code 

4. git add <file_name>
5. git commit -m "MC-37 relevant message"
6. git push --set-upstream origin dev/MC-37
7. git checkout master

Go to the github

8. create pull request from **dev/MC-37 --> master**