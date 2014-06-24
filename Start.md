---

####Basic Accounts
note: use same email

1. create a [github] account
2. create a [gravatar] account
  * upload photo
3. create a [stackoverflow] account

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
3. Proceed to next section
 
---

####Linux (CentOS) setup
1. install all the packages

        sudo yum install git bash-completion vim curl fortune-mod ruby
        curl -Lo- https://bit.ly/janus-bootstrap | bash

  * [how to install ruby][installruby]
  * [how to install python][installpython]
  * [how to install tomcat][installtomcat]

---

####GitHub setup
1. create repo dot
2. create repo username.github.io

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
[setupruby]: https://www.digitalocean.com/community/articles/how-to-install-ruby-on-rails-on-centos-6
[setuppython]: http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/
[setuptomcat]: http://www.davidghedini.com/pg/entry/install_tomcat_7_on_centos