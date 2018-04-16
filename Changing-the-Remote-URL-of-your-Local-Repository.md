# Changing the Remote of you local repository

## In CLion

In CLion, go to VCS -> Git -> Remotes... and you should see the following screen:

![Remote URL before changing][remote_before_changing]
[remote_before_changing]: https://www.dropbox.com/s/lojod76ghyzl626/commit-git.png?dl=1

## In a terminal

In a terminal issue the following command in any directory of the project. The first command sets the URL of the remote. The second command merely prints out the result of the previous command, and, while informative, is not required.

```bash
$ git remote set-url origin http://github.com/<your-github-username>/<your-repository-name>.git
$ git remote -v
origin	https://github.com/<your-github-username>/<your-repository-name>.git (fetch)
origin	https://github.com/<your-github-username>/<your-repository-name>.git (push)
```