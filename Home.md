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
http://ec2-13-126-51-222.ap-south-1.compute.amazonaws.com:8080

==================================================================================================================
WordPress Problem Statement : 
after stopping and restarting the micro instance (in an effort to minimize the charges), I was given a new Public DNS address. 
I restarted the httpd and mysqld services. When I tried to access my admin backend with this new URL, 
I kept getting redirected to the previous Public DNS which no longer exists...
==================================================================================================================
Reason :
WP-Admin will redirect to the siteurl option set in the wp_options table
appears like an issue why should it store site_url
==================================================================================================================
Workaround:
Fire below 4 queries in MySQL console to update to nee address:
UPDATE wp_options SET option_value = replace(option_value, 'http://www.old-domain.com', 'http://www.new-domain.com') WHERE option_name = 'home' OR option_name = 'siteurl';

UPDATE wp_posts SET guid = replace(guid, 'http://www.old-domain.com','http://www.new-domain.com');

UPDATE wp_posts SET post_content = replace(post_content, 'http://www.old-domain.com', 'http://www.new-domain.com');

UPDATE wp_postmeta SET meta_value = replace(meta_value,'http://www.oldurl','http://www.newurl');
restart httpd ,mysqld opn browser in incogniot or  new store

details:https://stackoverflow.com/questions/17709721/wordpress-admin-redirects-to-previous-ec2-public-dns