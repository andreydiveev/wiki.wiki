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
    $ sudo mcedit /etc/shells  # and add the path to git-shell from last command
    $ chsh git

    $ git remote add origin git@gitserver:/opt/git/project.git

[Git stash](http://git-scm.com/book/ru/v1/%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-Git-%D0%9F%D1%80%D1%8F%D1%82%D0%B0%D0%BD%D1%8C%D0%B5) 

    $ git stash list
    $ git stash drop
    $ git stash drop stash@{0} 