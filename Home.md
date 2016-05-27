Welcome to the jenkins wiki!
## 安装jenkins
[安装jenkins教程](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu)
### installation
wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -

sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

sudo apt-get update

sudo apt-get install jenkins

### upgrade
sudo apt-get update

sudo apt-get install jenkins

[哥哥的jenkins地址](http://45.32.54.208:8080/)

## jenkins 上android打包