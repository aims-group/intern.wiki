---

####Basic Accounts
note: use personal / school email

1. create a [github] account
2. create a [gravatar] account
  * upload photo
3. create a [stackoverflow] account

---

####Mac setup
1. Download and install these from MacPatch / Software Catalog
  * Adobe Reader, Adobe Flash Player, Firefox ESR, xPh3, XQuartz, Stretch Break, Java 1.7, Xcode, Command Line Tools, Cisco Jabber Client

2. Configure your Mac  
  * Open settings, mouse, change right click from primary action to secondary action
  * Click the background to have finder show up at the top menu bar, click Finder, Preferences. Under General un-check all four options for 'Show these items on the desktop:' Under Sidebar, Favorites check the house with your computers name next to it.
  * Remove all icons from the dock but Finder, Settings, Safari
  * Press `Apple` & `spacebar` type in Terminal and press enter
  * Right click on Terminal, Options, Keep in dock
  * Press `Apple` & `spacebar` type in Firefox and press enter
  * Right click on Firefox, Options, Keep in dock
  * Click Finder in the Dock, your computers name. Right Click and create a new folder 'Applications'
  * Check your certificates for FIREFOX are installed https://nst-int.llnl.gov/cspca.crt (check all the boxes)

3. Admin privileges 
  * put in a request at [ears.llnl.gov](http://ears.llnl.gov)
  * will need to wait a day or two to finish

4. Download and install
  * [PyCharm][pycharm]
  * [Sublime][sublime]
  * [SQLiteBrowser][sqlitebrowser]
  * [Mou][mou]

5. Update bash: Click on Terminal in the Dock [vim tutorial][vimt]

        cd
        mkdir workbench
        mkdir projects
        cd projects
        git clone https://github.com/aims-group/intern.git
        cp intern/basic-dot/.bash* ~/
        cp intern/basic-dot/.vimrc ~/
        cd
        source .bash_profile

6. Install homebrew

         cd ~/
         mkdir homebrew
         curl -L http://github.com/Homebrew/homebrew/tarball/master | tar xz --strip 1 -C homebrew
       * To search for a package called 'package_name': 
            
            brew search package_name  
       * To install a package called 'package_name': 
            
            brew install package_name  


7. Setup vim
          
        cd 
        brew install macvim
        curl -k -Lo- https://bit.ly/janus-bootstrap | bash

  * To update vim (janus)

          cd ~/.vim
          rake

  * Add this to the end of the .vimrc file `vim .vimrc`

          autocmd VimEnter * NERDTree
          autocmd VimEnter * wincmd p
          let NERDTreeShowHidden=1
          colorscheme Vividchalk

8. Setup wget

        brew install wget
        cd ~/workbench
        mkdir cert
        cd cert/
        wget https://nst-int.llnl.gov/cspca.crt


9. Setup Python

          pip install virtualenv --cert=~/workbench/cert/cspca.crt
 
  * Virtual ENV - [Chris Scott](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/)
 
10. Setup jekyll

        cd
        gem install execjs jekyll --user-install

11. Test to see jekyll worked
        
        cd ~/projects
        jekyll new test
        rm -rf test

---

####GitHub setup
1. create a repo named 'dot'
2. create a repo named 'username.github.io'
3. create [ssh key][githubssh] and save to github
4. clone repos

        cd ~/projects
        git clone git@github.com:USERNAME/USERNAME.github.io.git
        git clone git@github.com:USERNAME/dot.git

[github]: https://github.com
[gravatar]: https://en.gravatar.com/site/login
[stackoverflow]: http://stackoverflow.com
[macbrew]: http://brew.sh 
[janus]: https://github.com/carlhuda/janus
[vm]: http://download.virtualbox.org/virtualbox/4.3.12/VirtualBox-4.3.12-93733-OSX.dmg
[cos]: http://centos.mirror.nac.net/6.5/isos/x86_64/CentOS-6.5-x86_64-bin-DVD1.iso
[ubuntu]: http://releases.ubuntu.com/14.04/ubuntu-14.04-desktop-amd64.iso
[setup]: http://extr3metech.wordpress.com/2012/10/25/centos-6-3-installation-in-virtual-box-with-screenshots/
[installruby]: https://www.digitalocean.com/community/articles/how-to-install-ruby-on-rails-on-centos-6
[installpython]: http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/
[installtomcat]: http://www.davidghedini.com/pg/entry/install_tomcat_7_on_centos
[installepel]: http://www.thegeekstuff.com/2012/06/enable-epel-repository/
[realjava]: http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-7-on-fedora-centos-red-hat-rhel/
[githubssh]: https://help.github.com/articles/generating-ssh-keys
[realjava-ubuntu]: http://news.softpedia.com/news/How-to-Install-Oracle-Java-in-Ubuntu-309861.shtml
[installtomcat-ubuntu]: https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get
[pycharm]: https://www.jetbrains.com/pycharm/specials/pycharm/pycharm.html?&utm_source=bing&utm_medium=cpc&utm_campaign=AMER_en_US-PST%2BMST_PyCharm_Branded&utm_term=PyCharm&utm_content=PyCharm_branded&gclid=CInXgsT_hs0CFQVHNwodnwkKuA&gclsrc=ds&dclid=CM6QlMT_hs0CFdYENwodqqkFEw
[sublime]: http://c758482.r82.cf2.rackcdn.com/Sublime%20Text%202.0.2.dmg
[sqlitebrowser]: http://sqlitebrowser.org
[mou]: http://25.io/mou/download/Mou.zip
[macvim]: http://download.cnet.com/MacVim/3000-2351_4-75331301.html
[vimt]: http://vim.wikia.com/wiki/Tutorial