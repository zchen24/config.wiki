# About
Basic Git tutorial. 

* Version Control
  * CVS + SVN 
  * Backup + Collaboration 
  * https://trac.lcsr.jhu.edu/cisst/timeline
* Install Git
  * Command line 
```
sudo apt-get install git 
```
  * synaptic 
```
sudo apt-get install synaptic
gksudo synaptic 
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
  * https://git.lcsr.jhu.edu/help/ssh
  * Profile setting ==> SSH Keys ==> Add SSH Key 
```
# 1 check existing .ssh key
cd ~/.ssh
ls
# 2 generate a new ssh key 
ssh-keygen -t rsa -C "your_email@example.com"
# 3 add you ssh key to gitlab
cat ~/.ssh/id_rsa.pub
```
* add project member 
  * settings --> new project member 
# basic workflow
* README: some meta info + documentation
* Add file: create a file  ```git add newfile.py```
```
#!/usr/bin/env python
print "hello world"
```
* change file: 
* diff 
  * ```git diff```
  * gitk 
* commit  
  * ```git ci -m "comment to this commit"```
  * ```git ci -am "comment to this comment"```
* push to origin 
* pull = fetch + merge
* branch 

# Submission 
* Tag your repository 
   * http://git-scm.com/book/en/Git-Basics-Tagging

# Others
* 
* Wiki + Markdown 
* .gitignore file 
   * https://github.com/zchen24/config/blob/master/git/gitignore/cpp.gitignore
* GUI tools
  * gitk 
  * rabbitvcs
  * qtcreator: IDE with version control tools integrated 
* Diff tools
  * meld 
  * ```sudo apt-get install meld```


# Reference
* http://gitready.com/