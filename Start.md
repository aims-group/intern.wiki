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

2. Download and install (save .app files to `/Users/USERNAME/Applications`)
  * [Sublime][sublime]
  * [Mou][mou]
  * [MacVIM][macvim]
  * check your certificates for FIREFOX are installed https://nst-int.llnl.gov/cspca.crt (check all the boxes)

3. Update bash: Click on Terminal in the Dock [vim tutorial][vimt]

        cd
        mkdir workbench
        mkdir projects
        cd projects
        git clone https://github.com/aims-group/intern.git
        cd intern/basic-dot
        cp .bash* ~/
        cp .vimrc ~/
        cd
        vim .bash_aliases   #change all USERNAME to your user name save exit file 
        source .bash_profile

  * Now we can use all the alias shortcuts python2, python3, pip2, pip3, wget, sublime, ...

4. Setup vim

        cd
        curl -k -Lo- https://bit.ly/janus-bootstrap | bash

  * to update vim (janus)

          cd ~/.vim
          rake

5. Add this to the end of the .vimrc file `vim .vimrc`

        autocmd VimEnter * NERDTree
        autocmd VimEnter * wincmd p
        let NERDTreeShowHidden=1

6. Setup wget

        cd ~/workbench/
        curl -O http://ftp.gnu.org/gnu/wget/wget-1.16.tar.gz
        tar -xzf wget-1.16.tar.gz
        cd wget-1.16
        ./configure --with-ssl=openssl --prefix=/Users/USERNAME/workbench/wget
        make && make install  
        
        #source and test
        source ~/.bash_profile
        wget --help

7. Setup Python
  * [current support versions](http://www.python.org/getit/)
  * [Python 2.7.8](http://www.python.org/getit/releases/2.7.8/)
 
          cd ~/workbench

          wget https://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.gz --no-check-certificate
          tar xf Python-2.7.8.tar.gz
          cd Python-2.7.8
          ./configure --prefix=/Users/USERNAME/workbench/Python2
          make && make install    
          cd ../
    
          wget https://pypi.python.org/packages/source/s/setuptools/setuptools-1.1.4.tar.gz --no-check-certificate
          tar -zxvf setuptools-1.1.4.tar.gz 
          cd setuptools-1.1.4
          /Users/USERNAME/workbench/python2 setup.py install --user
          cd ../
    
          wget http://pypi.python.org/packages/source/p/pip/pip-1.4.1.tar.gz --no-check-certificate
          tar -zxvf pip-1.4.1.tar.gz
          cd pip-1.4.1
          /Users/USERNAME/workbench/python2 setup.py install --user
          cd ../

  * now that we have python 2.7 and pip 2.7 we can install python packages

          /Users/USERNAME/.local/bin/pip-2.7 install X

  * [Python 3.3.3](http://www.python.org/getit/releases/3.3.3/)
 
          cd ~/workbench

          wget http://www.python.org/ftp/python/3.3.3/Python-3.3.3.tgz --no-check-certificate 
          tar xf Python-3.3.3.tgz 
          cd Python-3.3.3
          ./configure --prefix=/Users/USERNAME/workbench/Python3
          make && make install
          cd ../
    
          wget https://pypi.python.org/packages/source/s/setuptools/setuptools-5.3.tar.gz --no-check-certificate
          tar -zxvf setuptools-5.3.tar.gz 
          cd setuptools-5.3
          /Users/USERNAME/workbench/python3 setup.py install --user
          cd ../
    
          wget https://pypi.python.org/packages/source/p/pip/pip-1.5.6.tar.gz --no-check-certificate
          tar -zxvf pip-1.5.6.tar.gz
          cd pip-1.5.6
          /Users/username/workbench/python3 setup.py install --user
          cd ../

  * now that we have python 3.3 and pip 3.3 we can install python packages

          /Users/USERNAME/.local/bin/pip3.3 install X

  * Virtual ENV
  * [Chris Scott](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/)

          /Users/USERNAME/workbench/Python2/bin/virtualenv env
          /Users/USERNAME/workbench/Python3/bin/virtualenv env

8. Setup jekyll

       gem install execjs jekyll

9. Test to see jekyll worked
        
        cd ~/projects
        jekyll new test
        rm -rf test

10. Setup Hyde

        pip2 install hyde BeautifulSoup4

11. If this fails install from source
 
        cd ~/workbench
        wget https://pypi.python.org/packages/source/h/hyde/hyde-0.8.8.tar.gz --no-check-certificate
        tar xvf hyde-0.8.8.tar.gz
        cd hyde-0.8.8/
        python2 setup.py install --user

12. test to see hyde works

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
[sublime]: http://c758482.r82.cf2.rackcdn.com/Sublime%20Text%202.0.2.dmg
[mou]: http://25.io/mou/download/Mou.zip
[macvim]: http://download.cnet.com/MacVim/3000-2351_4-75331301.html
[vimt]: http://vim.wikia.com/wiki/Tutorial