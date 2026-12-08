\#1. Paste the conflict block from step A4 and explain what each marker means.

Ans: <<<<<<<HEAD

&#x20;    Mess timings: 8:00 AM to 9:30 AM

&#x20;    =======

&#x20;    Mess timings: 7:00 AM to 8:30 AM

&#x20;    >>>>>>>Warden-update

&#x20;    <<<<<<< HEAD starts the version from my branch.=======seperates the two versions.>>>>>>> warden-update ends the version from the warden's branch.



\#2. Why is git revert right for the wrong "Holiday tomorrow" notice,and git reset wrong?

Ans: git revert adds a new commit to undo the wrong notice and keeps the history.git reset moves the branch back and could cause problems for people who already have shared the work 

&#x20;           

\#3. complete the table from your reset practice.

&#x20;   command           commit removed from current branch?        changes staged?        changes in working files?

&#x20;   reset --soft                     yes                               yes                          yes

&#x20;   reset --mixed                    yes                                no                           yes

&#x20;   reset --hard                     yes                                no                           no



\#4. What steps would you give a roommate who lost a commit after git reset --hard?

Ans: Run git reflog and find the lost commit's hash.then run git reset --hard <hash> using the hash.check git log to make sure the commit is back.



\#5. When is git stash better than a "WIP" commit,and when is it worse?

Ans: stash is useful when i need to pause unfinished work for a short time.A WIP commit is better when i want a clear record of the work.stash can be easy to forget and bringing it back may cause a conflict.

