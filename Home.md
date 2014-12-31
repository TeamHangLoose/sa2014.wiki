# Welcome to the sa2014 wiki!

***


## This article describe how to run the site in a few steps on your enviromnent.
### Recommendations: NETBEANS, APACHE Web Server, PHP, MySQL, 

1. Clone or download the complete source code to your desktop.

2. Start Netbeans.
In the Projects area, choose PHP Application with Existing Sources and click Next.
The New PHP Project > Name and Location panel opens. In the Project Name text field, enter the name of the project. In the Project Name text field, enter the name of the project.
In the Sources Folder field, specify the folder from where you want to import the source files.
From the Default Encoding dropdown list, choose the default encoding for your project. If you want to store NetBeans metadata in a different location than your source files, select "Put NetBeans metadata into a separate directory." For example, you might want to store your sources in your document root but the NetBeans metadata in your NetBeansProjects directory

3. Browse in Netbeans to sa2014/source Files/config/autoload/doctrineconnection.local.php

4. Create a new database in MySQL with: Create database 'YOUR DATABASENAME' 


5. Put the folow code in there (doctrineconnection.php)
   `
   <?php
return array(
  'doctrine' => array(
    'connection' => array(
      'orm_default' => array(
        'driverClass' =>'Doctrine\DBAL\Driver\PDOMySql\Driver',
        'params' => array(
          'host'     => 'localhost',
          'port'     => '3306',
          'user'     => 'YOUR-MySQL USER',
          'password' => 'YOUR-MySQL PASSWORD',
          'dbname'   => 'YOUR DATABASENAME',
)))));`

6. Go to yut hosts file in your OS and create a new entry like:
   ` 127.0.0.1   sa2014.local `

7. In the php installtion folder search tthe php.ini file. Follow extensions must be enabled by erase the # 
   ` extension=php_openssl.dll`
  ` extension=php_pdo_mysql.dll`
  ` extension=php_fileinfo.dll`
  ` extension=php_gd2.dll`
  ` extension=php_mysql.dll`
  ` extension=php_mysqli.dll `






