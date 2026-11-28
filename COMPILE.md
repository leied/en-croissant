To compile and get this on MacOS, do the following: 

```zsh
gh workflow run mac-build.yml
gh run watch
gh run download -n en-croissant-mac
tar -xzf ec.tar.gz
```

However, you probably would need to run the following first: 

```zsh
gh repo set-default (gh api user -q .login)/en-croissant
```
