Git notes:


`git remote add origin git@github.com:andreydiveev/meet2.me.git`

*****************************************

Git: delete last commit

`# git reset --soft HEAD~1`

*****************************************

Get serve

    $ sudo adduser git
    $ su git
    $ cd
    $ mkdir .ssh && chmod 700 .ssh
    $ touch .ssh/authorized_keys && chmod 600 .ssh/authorized_keys

    $ cat /etc/shells   # see if `git-shell` is already in there.  If not...
    $ which git-shell   # make sure git-shell is installed on your system.
    $ sudo vim /etc/shells  # and add the path to git-shell from last command

    $ git remote add origin git@gitserver:/opt/git/project.git
