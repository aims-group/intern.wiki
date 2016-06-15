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

2. Download and install (save .app files to `$HOME/Applications`, then double-click the icons and install the applications)
  * [PyCharm][pycharm]
  * [Sublime][sublime]
  * [SQLiteBrowser][sqlitebrowser]
  * [Mou][mou]
  * check your certificates for FIREFOX are installed https://nst-int.llnl.gov/cspca.crt (check all the boxes)
  * Move the cert file
        cd ~/homebrew
        mkdir cert
        cd cert
        mv ~/Downloads/cspca.crt .

3. Update bash: Click on Terminal in the Dock [vim tutorial][vimt]

        cd
        mkdir workbench
        mkdir projects
        cd projects
        git clone https://github.com/aims-group/intern.git
        cp intern/basic-dot/.bash* ~/
        cp intern/basic-dot/.vimrc ~/
        cd
        source .bash_profile

4. Install homebrew

         cd ~/
         mkdir homebrew
         curl -L http://github.com/Homebrew/homebrew/tarball/master | tar xz --strip 1 -C homebrew
   <p>**Note: brew usage examples**</br>
      _To search for a package called 'package_name':_</br>
      brew search package_name</br>
      _To install a package called 'package_name':_</br>
      brew install package_name</br>
   </p>

5. Setup vim
          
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

6. Setup wget

        brew install wget
        cd ~/workbench
        mkdir cert
        cd cert/
        wget https://nst-int.llnl.gov/cspca.crt


7. Setup Python

  * Python 2
  
          brew install python
          
  * now that we have python 2.7 and pip 2.7 we can install python packages

          pip2 install virtualenv --cert=~/workbench/cert/cspca.crt
          mv ~/homebrew/bin/virtualenv ~/homebrew/bin/virtualenv-2.7

  * Python 3

          brew install python3

  * now that we have python 3 and pip 3 we can install python packages

          pip3 install virtualenv --cert=~/workbench/cert/cspca.crt
          mv ~/homebrew/bin/virtualenv ~/homebrew/bin/virtualenv-3.5

  * Virtual ENV - [Chris Scott](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/)
  * double check your path and that virtualenv2 python --version is 2 and virtualenv3 python --version is 3
      
          virtualenv2 env2  # for Python2
          virtualenv3 env3  # for Python3

8. Setup jekyll

        cd
        gem install execjs jekyll --user-install

9. Test to see jekyll worked
        
        cd ~/projects
        jekyll new test
        rm -rf test

10. Setup Hyde

        pip2 install hyde BeautifulSoup4

11. test to see hyde works

        cd ~/projects
        mkdir test
        cd test
        hyde create
        cd ../
        rm -rf test

---

####GitHub setup
1. create repo dot
2. create repo username.github.io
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