###Creating your personal website.
At this point you have created a basis static website, and any changes to menus have to be made to every page.
Your site should be up online at http://username.github.io Time to convert the site to markdown and test out Hyde and then Jekyll.

####Hyde
1. clone the webshooter repo

        cd ~/projects
        git clone https://github.com/mattben/webshooter.git
  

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

        cd ~/projects/webshooter
        python webengine.py http://username.github.io http://username.github.io media/images site hyde

4. edit / review new markdown files 

        cd ~/projects/webshooter/completed_files

5. copy new markdown files in to hyde project

        cd ~/projects/webshooter/completed_files
        chmod 775 *.html
        cp *.html ../../username-hyde/content

6. test hyde site

        cd ~/projects/username-hyde
        hyde gen
        
####Jekyll
1. clone the webshooter repo

        cd ~/projects
        git clone https://github.com/mattben/webshooter.git
  

2. Use webshooter.py to create a hyde site

        cd ~/projects/webshooter
        python3 webshooter.py new

        style> jekyll
        longname> My summer website
        shortname> username
        template> 1
        pages> Home, about, work, school, community

        mv username ../username-jekyll

3. Use webengine.py to generate the markdown pages for the hyde site

        cd ~/projects/webshooter
        python2 webengine.py http://username.github.io http://username.github.io media/images site jekyll

4. edit / review new markdown files 

        cd ~/projects/webshooter/completed_files

5. copy new markdown files in to jekyll project

        cd ~/projects/webshooter/completed_files
        chmod 775 *.md
        cp *.md ../../username-jekyll/

6. test jekyll site

        cd ~/projects/username-jekyll
        jekyll build
        jekyll s

####Django
re create you static website as a django app