Starting documentation https://developer.github.com/v3/

Write a python script that reports back the number of repos (and there names) for each organization stored in a settings file. Do each of the following in a function so we can add features as we go.

**Step one**

1. main calls load_orgs()
2. load_orgs() read in orgs.txt (one org per line) in to a list
3. main calls report_orgs()
4. report_orgs() for each org in orgs_list print "total number or repos is X" followed by a list of names (*hint*)

**example**

orgs.txt

    ESGF
    UV-CDAT
    webshootertk

github.py

    python github.py
    Loading orgs.txt
    ESGF has 20 repos
      esgf-web-fe
      esgf-node-manager
      ...
    UV-CDAT has 12 repos
      uvcdat
      uvcdat-devel
      ...
    webshootertk has 6 repos
      webshooter
      webengine
      ...
    ending 

**Step 2**

add a flag to only show repo counts and not the list of there names

The Goal is for me to run a script that will do a `git fetch --all` on all my organizations and clone any repos I don't have locally. [script thus far](https://github.com/webshootertk/utilitybelt/blob/master/git_updater.py). [a second script](https://github.com/webshootertk/utilitybelt/blob/master/orgs_checker.py).