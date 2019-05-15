# Moving Sardana Controllers to Their Own Repository

## Intro

Let's try to move some controllers to its specific python project.


## Steps

- Clone the existing repo in a new directory

```shell
git clone https://anmilan@git.code.sf.net/p/sardana/controllers.git
cd controllers
```

- Remove everything except the files to keep

```shell
git filter-branch --prune-empty --subdirectory-filter python/motor/IcePAPCtrl -- --all
```

- Create a new project using the cookiecutter template

```shell
cookiecutter gh:amilan/cookiecutter-sardana-ctrl
```

or if you already have the project checked out:

```shell
cookiecutter cookiecutter-sardana-ctrl
```
And follow the instructions that will appear

- Move the files to the previously created temp repo

Inside the new project:

```shell
mv * path/to/the/old/icepap/controller/
```
And don't forget the .files:

- .gitignore
- .bumpversion.cfg

- Move the files to their folders

```shell
git mv IcePAPCtrl.py IcePAPCtrl/
git mv icepap* IcePAPCtrl/
```

- Change the git remote to point to the new controller repository

```shell
git remote rename origin old-origin
git remote add origin git@gitlab.maxiv.lu.se:antmil/sardana-controller-icepap.git
```
or

```shell
git remote remove origin
git remote add origin git@your_git_repo.git
```

- Commit and push
Add the new files to the git repo
Commit and Push.

```shell
git push -u origin --all
git push -u origin --tags
```

And finally, you can rename the folder containing the full project, or you can
just git clone the new repository.

## In case we want a single file

In case that we want to extract a controller that is in a single file instead
of a directory, follow the same process as before, but now add the following
step to remove unnecessary files:

```shell
git filter-branch -f --prune-empty --index-filter 'git rm --cached
--ignore-unmatch $(git ls-files | grep -v "tmarc.xsl\|check-pazpar2.sh")'
```

