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
