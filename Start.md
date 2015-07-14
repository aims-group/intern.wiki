---

####Basic Accounts
note: use same email

1. create a [github] account
2. create a [gravatar] account
  * upload photo
3. create a [stackoverflow] account

---

### Don't forget to open your ports!
And add your certificates https://nst-int.llnl.gov/cspca.crt (firefox)

---
####Mac setup
1. Download and install these from MacPatch / Software Catalog
  * Adobe Reader, Adobe Flash Player, Firefox ESR, xPh3, XQuartz, Stretch Break, Java 1.7, Xcode, Command Line Tools
2. Download and install
  * Sublime
  * Mou
  * MacVIM
 
3. update bash


3. Setup vim

        curl -k -Lo- https://bit.ly/janus-bootstrap | bash

4. It may fail but that is okay, its not a package we care about, next add this to the end of the .vimrc file

        autocmd VimEnter * NERDTree
        autocmd VimEnter * wincmd p
        let NERDTreeShowHidden=1

5. Add certs

         mkdir /usr/local/certs
         cd /usr/local/certs
         sudo wget http://adpkicert.llnl.gov/rootca.llnl.gov_LLNL%20AD%20Root%20CA.crt
         sudo mv rootca.llnl.gov_LLNL\ AD\ Root\ CA.crt my.crt

6. Setup wget

        cd ~/workbench/
        curl -O http://ftp.gnu.org/gnu/wget/wget-1.16.tar.gz
        tar -xzf wget-1.16.tar.gz
        cd wget-1.16
        ./configure --with-ssl=openssl --prefix=/Users/username/workbench/wget
        make && make install  
        
        #add this next line to your ~/.bash_aliases
        alias wget='/Users/username/workbench/wget'

        #source and test
        source ~/.bash_profile
        wget --help

7. Setup Python

6. Setup jekyll

       gem install execjs jekyll

7. Test to see jekyll worked
        
        cd
        mkdir Projects
        jekyll new test
        rm -rf test

8. Setup Hyde

        pip --cert /usr/local/certs/my.crt install hyde
        sudo pip install BeautifulSoup4

9. If this fails install from source
 
        cd
        mkdir devtools
        cd devtools
        wget https://pypi.python.org/packages/source/h/hyde/hyde-0.8.8.tar.gz#md5=a9445de65568d31dbbd03106f83751c8 --no-check-certificate
        tar xvf hyde-0.8.8.tar.gz
        cd hyde-0.8.8/
        sudo python setup.py install

10. test to see hyde works

        cd
        mkdir Projects
        cd Projects
        mkdir test
        cd test
        hyde create
        cd ../
        rm -rf test

11. [install java][realjava-ubuntu]
12. [install tomcat][installtomcat-ubuntu] **optional**

---

####GitHub setup
1. create repo dot
2. create repo username.github.io
3. create [ssh key][githubssh] and save to github
4. clone repos

        cd
        mkdir Projects
        cd Projects
        git clone git@github.com:username/username.github.io.git
        git clone git@github.com:username/dot.git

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