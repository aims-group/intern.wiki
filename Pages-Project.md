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
        pip2 install -U -r requirments.txt
        python2 webshooter.py new

        style> jekyll
        longname> My summer website
        shortname> mysite
        template> 1
        pages> Home, about, work, school, community

  Let's move our site out of the webshooter directory to keep things clean.

        mv mysite ../mysite-jekyll

3. Use webengine.py to generate the markdown pages for the hyde site

        cd ~/projects/webengine
        pip2 install -U -r requirments.txt
        python2 webengine.py http://username.github.io http://username.github.io media/images site jekyll

        p.s.: in case the following error shows up "bs4.FeatureNotFound: Couldn't find a tree builder with the features you requested: html5lib. Do you need to install a parser library?" just go to ~/homebrew and install html5lib " pip2 install html5lib  --cert=~/workbench/cert/cspca.crt"


4. edit / review new markdown files 

        cd ~/projects/webengine/completed_files

5. copy new markdown files in to jekyll project

        cd ~/projects/webengine/completed_files
        chmod 775 *.md
        cp *.md ../../mysite-jekyll/

6. test jekyll site

        cd ~/projects/mysite-jekyll
        jekyll s
7. go to the server address(while it is running) plus the name of any .html of your static website that had a a new markdown created. example:


        http://127.0.0.1:4000/about.html 


