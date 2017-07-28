These were the exact commands needed to install Signbank on (1) RHEL7 on a (2) new VM with full rights (neither of which are requirements for Signbank), July 2017. That is, this page is intended to be helpful for future Signbank installations, but might not be fully up-to-date or applicable in your case.

```
#Install Python
sudo yum install python34
sudo yum install python34-setuptools

#Install pip en virtualenv
sudo easy_install-3.4 pip
sudo pip3 install virtualenv
sudo pip3 install virtualenvwrapper

#Install Apache
sudo yum install httpd

#Setup the virtualenv (setting the rights correctly omitted)
cd /var/www
virtualenv -p python3 signbank
cd signbank
source bin/activate
pip install django django-tagging django-reversion django-summernote django-bootstrap3 

#Setup the application itself
git clone https://github.com/Signbank/NGT-signbank.git repo
mkdir writable/
```