# About
Basic Git tutorial. 

* Version Control
  * CVS + SVN 
  * Backup + Collaboration 
  * https://trac.lcsr.jhu.edu/cisst/timeline
* Install Git
```
sudo apt-get install git 
```
* GitLab
  * https://git.lcsr.jhu.edu
  * Login using JHED 
  * Private 
* Create New Project 
  * Name: dialtone
* Git global setup 
  * https://github.com/zchen24/config/blob/master/git/.gitconfig
* Create Repository
```
mkdir dialtone
cd dialtone
git init
touch README
git add README
git commit -m 'first commit'
git remote add origin git@git.lcsr.jhu.edu:zchen24/dialtone.git
git push -u origin master
```
* Generate & add SSH keys
  * https://help.github.com/articles/generating-ssh-keys

# Submission 
* Tag your repository 
   * http://git-scm.com/book/en/Git-Basics-Tagging

# Others
* Wiki + Markdown 
  * 








# Reference
* http://gitready.com/