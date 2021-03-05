1. git fetch -v --all 
2. git rebase 
3. git checkout -b dev/MC-37

Commit new code 

4. git add <file_name>
5. git commit -m "MC-37 relevant message"
6. git push --set-upstream origin dev/MC-37
7. git checkout master

Go to the github

8. create pull request from **dev/MC-37 --> master**
9. Merge pull request
10. Delete branch (if not deleted automatically)
11. Verify your code in master branch

Go to the terminal

12. git fetch -v --all 
13. git rebase 

Verify code in master branch in local

12. git branch -d dev/MC-37

Follow from beginning