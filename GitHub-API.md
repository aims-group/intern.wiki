Starting documentation https://developer.github.com/v3/

Write a python script that reports back the number of repos (and there names) for each organization stored in a settings file. Do each of the following in a function so we can add features as we go.

**Step one**

1. main calls load_orgs()
2. load_orgs() read in orgs.txt (one org per line) in to a list
3. main calls report_orgs()
4. report_orgs() for each org in orgs_list print "total number or repos is X" followed by a list of names (*hint*)

**example**

local_settings.py

    ESGF
    UV-CDAT
    webshootertk

example output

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

The Goal is for me to run a script that will do a `git fetch --all` on all my organizations and clone any repos I don't have locally. 

[script thus far](https://github.com/webshootertk/utilitybelt/blob/master/git_updater.py). 

[a second script](https://github.com/webshootertk/utilitybelt/blob/master/orgs_checker.py).

another possibility is that in the local_settings.py we will need the github `OAUTH_TOKEN` which means we'll be able to do a `git clone git@github:org/repo` which gives me read and write where as `git clone https:github.com/org/repo` only gives me read access.

another example local_settings.py could look like these.

    base_directoy = "/Users/username/projects/"
    organizations = ['ESGF', 'UV-CDAT', 'aims-group', 'PCMDI', 'cf-convention', 'webshootertk', 'archive-arm', 'acme-oui', 'OpenGeoscience']
    users = ['USERNAME']
    OAUTH_TOKEN = 'xyxyxyxyxyxyxyxyxyxyxyxyxyx'

**Step 3**

add `base_path` to the local_settings.py

    base_path = /Users/username/projects

in that directory will be folders with the names of the orgs

    > aims-group
      > intern
    > ESGF
    > UV-CDAT
    > webshootertk
    > folder-not-in-file

now running `python github.py` will put the names in the file in a list and loop through the list. the first one is aims-group so it will go in base_path/aims-group and make sure all the repos listed have a folder. if not then it needs to clone it. Once all the repos for the org are then it will go through them all and do a `git fetch --all`.

    for all org in orgs
      repos = get-repos-for-org
      for repo in repos
        if base_path/org/repo exists
          git fetch -all (in base_path/org/repo)
        else
          git clone https://github.com/org/repo (in base_path/org)

now I can easily make sure I have a full back up of all our repos!