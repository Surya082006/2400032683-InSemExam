Microsoft Windows [Version 10.0.26100.6899]
(c) Microsoft Corporation. All rights reserved.

D:\frontend_frameworks\exam\Insem>git init
Reinitialized existing Git repository in D:/frontend_frameworks/exam/Insem/.git/

D:\frontend_frameworks\exam\Insem>git add .

D:\frontend_frameworks\exam\Insem>git commit -m "initial commit
[master (root-commit) c086f06] initial commit
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 App.jsx

D:\frontend_frameworks\exam\Insem>
D:\frontend_frameworks\exam\Insem>git status
On branch master
nothing to commit, working tree clean

D:\frontend_frameworks\exam\Insem>git branch feature1

D:\frontend_frameworks\exam\Insem>git branch feature2

D:\frontend_frameworks\exam\Insem>git checkout feature1
Switched to branch 'feature1'

D:\frontend_frameworks\exam\Insem>git add App.jsx

D:\frontend_frameworks\exam\Insem>git checkout feature2
Switched to branch 'feature2'

D:\frontend_frameworks\exam\Insem>git add App.jsx

D:\frontend_frameworks\exam\Insem>git status
On branch feature2
nothing to commit, working tree clean

D:\frontend_frameworks\exam\Insem>git checkout master
Switched to branch 'master'

D:\frontend_frameworks\exam\Insem>git merge feature1
Already up to date.

D:\frontend_frameworks\exam\Insem>git merge feature2
Already up to date.