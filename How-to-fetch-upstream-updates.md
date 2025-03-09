## what I did 
### opened cmd in GithubDesktop
* ![image](https://github.com/user-attachments/assets/06d5498e-78e0-4c92-ab64-c56b990a15a2)

### tried to add the upsteam but it was not necessary
```
E:\jamad_files\Pixelorama>git remote add upstream https://github.com/Orama-Interactive/Pixelorama.git
error: remote upstream already exists.

E:\jamad_files\Pixelorama>git remote -v
origin  https://github.com/jamad/Pixelorama.git (fetch)
origin  https://github.com/jamad/Pixelorama.git (push)
upstream        https://github.com/Orama-Interactive/Pixelorama.git (fetch)
upstream        https://github.com/Orama-Interactive/Pixelorama.git (push)

```

### fetched upsteam data. No errors

```
E:\jamad_files\Pixelorama>git fetch upstream

```

### tried to rebase but got some errors
```
E:\jamad_files\Pixelorama>git rebase upstream/master
error: cannot rebase: You have unstaged changes.
error: Please commit or stash them.

E:\jamad_files\Pixelorama>git stash
Saved working directory and index state WIP on master: afe1ea93 Update README.md
```
