Welcome to the shiny developers wiki!

Committing changes for all apps:

```bash
git submodule foreach 'git add .'
git submodule foreach 'git commit -m "message"'
git submodule foreach 'git push origin HEAD:master'
```