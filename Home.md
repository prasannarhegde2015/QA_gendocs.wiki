Welcome to the QA_gendocs wiki!

An Example my favourite Xpath Location strategy


**//a[contains(text(),"ServiceNow")]/../following-sibling::td[4]/a/img**



Getting root password for mysql on RHEL on AWS linux
Done on RHEL: AWS 

"https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm"
yum install mysql-community-server
grep grep 'temporary password' /var/log/mysqld.log
mysql -u root -p 


Took me 8hrs to fix permission problen om RHEL AWS
Fix was : 
` chcon -Rv --type=httpd_sys_content_t /var/www/html/blog/`

AWS: wordpress
http://ec2-52-66-158-171.ap-south-1.compute.amazonaws.com/blog/index.php/2017/05/28/using-amazon-web-service/