Ubuntu Wily / Xenial / Yakkety
```
sudo apt-get install git git-remote-hg mercurial
git clone hg::https://bitbucket.org/eigen/eigen
cd eigen
git remote add github https://github.com/RobotLocomotion/eigen-mirror.git
git push github master
```
Do not clone to a case-insensitive filesystem.