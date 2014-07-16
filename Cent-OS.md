####Linux (CentOS) setup (incomplete)
1. install all the packages

        sudo yum install git bash-completion vim curl fortune-mod gd gd-devel php-gd
        curl -Lo- https://bit.ly/janus-bootstrap | bash

2. [install epel repo][installepel] (Error)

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

[setup]: http://extr3metech.wordpress.com/2012/10/25/centos-6-3-installation-in-virtual-box-with-screenshots/
[installruby]: https://www.digitalocean.com/community/articles/how-to-install-ruby-on-rails-on-centos-6
[installpython]: http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/
[installtomcat]: http://www.davidghedini.com/pg/entry/install_tomcat_7_on_centos
[installepel]: http://www.thegeekstuff.com/2012/06/enable-epel-repository/
[realjava]: http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-7-on-fedora-centos-red-hat-rhel/