Replace in all files recursive (via sed):

    find ./ -type f -exec sed -i -e 's/apple/orange/g' {} \;

Print specific line of file (e.g. line 5):

    $ sed -n 5p filename

