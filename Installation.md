
### A quick guide to create and link properly your DesyTau/CPinHToTauTau working repository 

1. Go to your `github` and fork the [DesyTau/CPinHToTauTau](https://github.com/DesyTau/CPinHToTauTau) and the [uhh-cms/cmsdb](https://github.com/uhh-cms/cmsdb) repositories.

2. From your workspace do:
```bash
git clone https://github.com/jmalvaso/CPinHToTauTau.git
```
3. Go inside `CPinHTauTau` repository
```bash
cd CPinHToTauTau/
```
and do:
```bash
git submodule update --init --recursive
```
4. Then set `cmsdb` as follow:

If you do not want to fork the `cmsdb` (not necessary though), you can do the following
```bash
cd CPinHToTauTau/modules/cmsdb
git remote remove origin
git remote add desytau https://github.com/DesyTau/cmsdb.git
git remote add upstream https://github.com/uhh-cms/cmsdb.git
```
else, in addition, inside `CPinHToTauTau/modules/cmsdb`, do
```bash
git remote add origin <link_to_your_forked_repo> e.g. git@github.com:jmalvaso/cmsdb.git [without <>]
```
5. Check if everything is in place by:
```bash
git remote -v
```
You should see something like this:
```bash
desytau https://github.com/DesyTau/cmsdb.git (fetch)
desytau https://github.com/DesyTau/cmsdb.git (push)
origin  <link_to_your_forked_repo> (fetch)  # if forked
origin  <link_to_your_forked_repo> (push)   # if forked
upstream        https://github.com/uhh-cms/cmsdb.git (fetch)
upstream        https://github.com/uhh-cms/cmsdb.git (push)
```
6. Besides, you need to pull the current `cmsdb` version from `DesyTau/cmsdb`:
```bash
git checkout master
git pull desytau master
```
You will may encounter some conflicts between `DesyTau/cmsdb` and `uhh-cms/cmsdb` that need to be resolved each time you pull... it is what it is!

7. Everything should be in a good shape now, go back to your local `CPinHToTauTau` repository:
 ```bash
cd ../..
```
and run the `setup.sh`:
```bash
source setup.sh <your_favorite_name> e.g. babushcha
```
Enjoy your perfectly github-linked local repository :)