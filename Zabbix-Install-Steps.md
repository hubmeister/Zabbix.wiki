This is a history of commands installing Zabbix on a AWS instance created from an AWS Linux AMI

      1  cat /etc/passwd
      2  pwd
      3  systemctl status firewalld.service
      4  vi /etc/selinux/config
      5  reboot
      6  yum install epel-release
      7  yum update
      8  rpm -ivh http://repo.zabbix.com/zabbix/2.4/rhel/7/x86_64/zabbix-release-2.4-1.el7.noarch.rpm
      9  yum install zabbix-server-mysql zabbix-web-mysql
     10  yum install zabbix-agent
     11  yum install zabbix-java-gateway -y
     12  um install httpd httpd-deve
     13  yum install httpd httpd-deve
     14  yum install mysql mysql-server
     15  yum install php php-cli php-common php-devel php-pear php-gd php-mbstring php-mysql php-xml
     16  systemctl start httpd
     17  systemctl enable httpd
     18  systemctl star
     19  systemctl start mysqld
     20  systemctl start mysql
     21  systemctl list-unit-files
     22  yum install mariadb-server mariadb
     23  systemctl start mariadb
     24  systemctl enable mariadb
     25  mysql_secure_installation
     26  vi /etc/httpd/conf.d/zabbix.conf
     27  systemctl restart httpd
     28  ls -l /etc/localtime
     29  rm /etc/localtime 
     30  ln -s /usr/share/zoneinfo/America/Boise /etc/localtime
     31  date
     32  mysql -u root -p
     33  cd /usr/share/doc/zabbix-server-mysql-2.4.5/create/
     34  cd /usr/share/doc/zabbix-server-mysql-2.4.6/create/
     35  ls
     36  mysql -u zabbix -p zabbix < schema.sql
     37  mysql -u zabbix -p zabbix < images.sql
     38  mysql -u zabbix -p zabbix < data.sql
     39  vi /etc/zabbix/zabbix_server.conf
     40  systemctl start mariadb.service
     41  systemctl enable zabbix-server
     42  systemctl start zabbix-server
     43  systemctl status zabbix-server
     44  systemctl start zabbix-agent
     45  ps -ef | grep zabbix
     46  netstat -nat | grep 10051
     47  ip addr
     48  pwd
     49  shutdown -h now
     50  sudo rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
     51  sudo yum install puppet-server
     52  facter
     53  pwd
     54  ls
     55  history > install-history
     56  vi install-history
     57  pwd
     58  ls
     59  shutdown -h now
     60  shutdown -h now
     61  ls
     62  more install-history 
     63  vi /etc/httpd/conf.d/zabbix.conf
     64  history
     65  vi /etc/httpd/conf.d/zabbix.conf
     66  history
     67  vi /etc/zabbix/zabbix_server.conf
     68  history | grep agent
     69  systemctl status zabbix-agent
     70  systemctl start zabbix-agent
     71  systemctl status zabbix-agent
     72  systemctl enable zabbix-agent