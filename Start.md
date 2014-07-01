---

####Basic Accounts
note: use same email

1. create a [github] account
2. create a [gravatar] account
  * upload photo
3. create a [stackoverflow] account

---

### Don't forget to open your ports!

---
####Mac setup
1. Download and install xcode & command line tools from the LLNL software manager
2. [macbrew]
        
        ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
        brew doctor
        brew install fortune
        brew install bash-completion
        brew install git
        brew install macvim
        brew install ruby
        gem install jekyll

3. [janus] (vim)

        curl -Lo- https://bit.ly/janus-bootstrap | bash

---

#### VM setup on a Mac

1. download and install [Oracle VM VirtualBox][vm] or ask for a VMWare Key from Tony
2. download and install [CentOS][cos] or [Ubuntu][ubuntu] (any other flavor of Linux your on your own)
3. Helpful [setup instructions][setup]
3. Proceed to next section (Ubuntu
 
---

####Linux (Ubuntu) setup
1. install all the packages

        sudo apt-get install git bash-completion vim curl fortune-mod php5-gd php5 mysql-server mysql-server mysql-client php5-mysql libsvn-dev ant sudo wget ruby nodejs rake python python-setuptools python-pip python3 python3-setuptools python3-pip

2. update .bashrc

        export GIT_SSL_NO_VERIFY=1

3. Setup vim

        curl -k -Lo- https://bit.ly/janus-bootstrap | bash

  * It will fail but that is okay, its not a package we care about, next add this to the end of the .vimrc file

            autocmd VimEnter * NERDTree
            autocmd VimEnter * wincmd p
            let NERDTreeShowHidden=1

4. Add certs

         sudo mkdir /usr/local/certs
         cd /usr/local/certs
         sudo wget http://adpkicert.llnl.gov/rootca.llnl.gov_LLNL%20AD%20Root%20CA.crt
         sudo mv ootca.llnl.gov_LLNL%20AD%20Root%20CA.crt my.crt

4. Setup jekyll

        sudo gem install execjs jekyll

  * Test to see jekyll worked
        
            cd
            mkdir Projects
            jekyll new test
            rm -rf test

5. Setup Hyde

        pip --cert /usr/local/certs/my.crt install hyde

  * if this fails install from source
 
            cd
            mkdir devtools
            cd devtools
            wget https://pypi.python.org/packages/source/h/hyde/hyde-0.8.8.tar.gz#md5=a9445de65568d31dbbd03106f83751c8 --no-check-certificate
            tar xvf hyde-0.8.8.tar.gz
            cd hyde-0.8.8.tar.gz
            sudo python setup.py install

  * test to see hyde works

            cd
            mkdir Projects
            cd Projects
            mkdir test
            cd test
            hyde create
            cd ../
            rm -rf test

6. [install java][realjava-ubuntu]
7. [install tomcat][installtomcat-ubuntu] **optional**
---

####Linux (CentOS) setup
1. install all the packages

        sudo yum install git bash-completion vim curl fortune-mod gd gd-devel php-gd
        curl -Lo- https://bit.ly/janus-bootstrap | bash

2. [install epel repo][installepel]

        sudo yum install php mysql-server mysql php-mysql svn ant sudo wget

3. No really install all the packages

        wget https://raw.githubusercontent.com/mattben/webshooter/master/esgf_preinstaller.py
        chmod 755 esgf_preinstaller.py
        python esgf_preinstaller.py
        sudo yum install *what the script says*

4. [install ruby][installruby]

        gem install jekyll

5. [install python][installpython]

        pip install hyde

6. [install java][realjava]
7. [install tomcat][installtomcat] **optional**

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

---

####Reading
1. [jekyll]
2. [hyde]
3. [bootstrap]
4. [python]
5. [django]
6. [git]
7. [markdown]

---

[github]: https://github.com
[gravatar]: https://en.gravatar.com/site/login
[stackoverflow]: http://stackoverflow.com
[macbrew]: http://brew.sh 
[janus]: https://github.com/carlhuda/janus
[jekyll]: http://jekyllrb.com
[hyde]: http://hyde.github.io
[bootstrap]: http://getbootstrap.com
[python]: https://www.python.org
[django]: https://www.djangoproject.com
[git]: http://git-scm.com
[vm]: http://download.virtualbox.org/virtualbox/4.3.12/VirtualBox-4.3.12-93733-OSX.dmg
[cos]: http://centos.mirror.nac.net/6.5/isos/x86_64/CentOS-6.5-x86_64-bin-DVD1.iso
[ubuntu]: http://releases.ubuntu.com/14.04/ubuntu-14.04-desktop-amd64.iso
[markdown]: http://github.github.com/github-flavored-markdown/
[setup]: http://extr3metech.wordpress.com/2012/10/25/centos-6-3-installation-in-virtual-box-with-screenshots/
[installruby]: https://www.digitalocean.com/community/articles/how-to-install-ruby-on-rails-on-centos-6
[installpython]: http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/
[installtomcat]: http://www.davidghedini.com/pg/entry/install_tomcat_7_on_centos
[installepel]: http://www.thegeekstuff.com/2012/06/enable-epel-repository/
[realjava]: http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-7-on-fedora-centos-red-hat-rhel/
[githubssh]: https://help.github.com/articles/generating-ssh-keys
[realjava-ubuntu]: http://news.softpedia.com/news/How-to-Install-Oracle-Java-in-Ubuntu-309861.shtml
[installtomcat-ubuntu]: https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get