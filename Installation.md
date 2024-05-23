
### A quick guide to create and link properly your DesyTau/CPinHToTauTau working repository 

1. Go to your github and fork the [DesyTau/CPinHToTauTau](https://github.com/DesyTau/CPinHToTauTau) and the [uhh-cms/cmsdb](https://github.com/uhh-cms/cmsdb) repositories.

2. From your workspace do:
```bash
git clone https://github.com/jmalvaso/CPinHToTauTau.git
```
3. Go inside CPinHTauTau repository
```bash
cd CPinHToTauTau/
```
and do:
```bash
git submodule update --init --recursive
```
4. Then set cmsdb as follow:
```bash
cd CPinHToTauTau/modules/cmsdb
git remote remove origin
git remote add desytau https://github.com/DesyTau/cmsdb.git (common repository)
git remote add upstream https://github.com/uhh-cms/cmsdb.git (original repository)
git remote add origin git@github.com:jmalvaso/cmsdb.git (your personal repository)
```
5. Check if everiything is in place by:
```bash
git remote -v
```
You should see something like this:
```bash
desytau https://github.com/DesyTau/cmsdb.git (fetch)
desytau https://github.com/DesyTau/cmsdb.git (push)
origin  git@github.com:jmalvaso/cmsdb.git (fetch)
origin  git@github.com:jmalvaso/cmsdb.git (push)
upstream        https://github.com/uhh-cms/cmsdb.git (fetch)
upstream        https://github.com/uhh-cms/cmsdb.git (push)
```
6. Besides, you need to pull the current cmsdb version from DesyTau/cmsdb:
```bash
git pull desytau master
```
You will may encounter some conflicts between DesyTau/cmsdb and uhh-cms/cmsdb that need to be resolved each time you pull... it is what it is!

7. Everything should be in a good shape now, go back to your local CPinHToTauTau repository:
 ```bash
cd ../..
```
and run the setup.sh:
```bash
source setup.sh dev
```
Enjoy your perfectly github-linked local repository :)