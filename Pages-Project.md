###Creating your personal website.
At this point you have created a basis static website, and any changes to menus have to be made to every page.
Your site should be up online at http://username.github.io Time to convert the site to markdown and test out Hyde and then Jekyll.

####Jekyll
1. clone the webshootertk repos

        cd ~/projects
        git clone https://github.com/webshootertk/webshooter.git
        git clone https://github.com/webshootertk/webengine.git
  

2. Use webshooter.py to create a jekyll site

        cd ~/projects/webshooter
        pip3 install -U -r requirements.txt
        python3 webshooter.py new

        style> jekyll
        longname> My summer website
        shortname> username
        template> 1
        pages> Home, about, work, school, community

        mv username ../username-jekyll

3. Use webengine.py to generate the markdown pages for the hyde site

        cd ~/projects/webengine
        pip2 install -U -r requirements.txt
        python2 webengine.py http://username.github.io http://username.github.io media/images site jekyll

4. edit / review new markdown files 

        cd ~/projects/webengine/completed_files

5. copy new markdown files in to jekyll project

        cd ~/projects/webengine/completed_files
        chmod 775 *.md
        cp *.md ../../username-jekyll/

6. test jekyll site

        cd ~/projects/username-jekyll
        jekyll s

####Hyde
1. See jekyll step one if not completed
2. Use webshooter.py to create a hyde site

        cd ~/projects/webshooter
        python3 webshooter.py new

        Style> Hyde
        longname> My summer website
        shortname> username
        template> 1
        pages> Home, about, work, school, community

        mv username ../username-hyde

3. Use webengine.py to generate the markdown pages for the hyde site

        cd ~/projects/webengine
        python webengine.py http://username.github.io http://username.github.io media/images site hyde

4. edit / review new markdown files 

        cd ~/projects/webengine/completed_files

5. copy new markdown files in to hyde project

        cd ~/projects/webengine/completed_files
        chmod 775 *.html
        cp *.html ../../username-hyde/content

6. test hyde site

        cd ~/projects/username-hyde
        hyde serve