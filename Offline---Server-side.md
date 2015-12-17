# Setting up the server-side environment

In this section, we introduce how to set up the environment on server-side to be able to use the functionality of MONDO Collaboration Framework.

## Subversion (SVN)

> "Subversion is an open source version control system. Founded in 2000 by CollabNet, Inc., the Subversion project and software have seen incredible success over the past decade. Subversion has enjoyed and continues to enjoy widespread adoption in both the open source arena and the corporate world." [Apache™ Subversion®](http://subversion.apache.org/)

##### Linux

> Install SVN ([Original tutorial](http://www.itzgeek.com/how-tos/linux/linux-mint-how-tos/install-apache-svn-on-linux-mint-17.html))


1. After updating repositories, issue the below command to install Apache webserver (To access SVN through http ).

	```sudo apt-get update```
	```sudo apt-get install apache2 apache2-utils```

1. Start the Apache and verify it by visiting http://your.ip.address.

	```sudo /etc/init.d/apache2 start```

1. Once the Apache is installed, issue the following command to install subversion.

	```sudo apt-get install subversion subversion-tools libapache2-svn```

1. Now create the root directory for repositories.

	```sudo mkdir /svn```

1. Configure virtual host in Apache.

	```sudo nano /etc/apache2/conf-enabled/svn.conf```

1. Place the following content.
	
	```
	<location /svn>
		DAV svn
		SVNParentPath /svn
		AuthType Basic
		AuthName "Authorization Realm"
		AuthUserFile /etc/subversion/svn.users
		AuthzSVNAccessFile /etc/subversion/access.control
		Require valid-user
	</location>
	
	```
	SVNParentPath /svn : Parent Directory without repository name.
	AuthUserFile /etc/svn.users : File need to be created for user details.
	AuthzSVNAccessFile /etc/subversion/access.control : File need to be created for access control rules.

1. Issue the command to create user for accessing repository and add the user details to /etc/svn.users file.
   * Use this command to create first user.
		```sudo htpasswd -cm /etc/svn.users admin```

   * Use the same command without c option to create additional users.
		```sudo htpasswd -m /etc/svn.users alice```
		```sudo htpasswd -m /etc/svn.users bob```

1. Issue the command to create access control file to /etc/access.control
   * Use this command to create file and open it
   		```sudo nano /etc/access.control```
   * Place the following content
   		```
   		[/]
		admin = rw
		
		[front1:/]
		alice = rw
		
		[front1:/macl.project]
		alice =
		
		[front2:/]
		bob = rw
		
		[front2:/macl.project]
		bob =
		```
		This will provide read/write access for the "admin" user. Alice will have read/write permission for "svn/front1" path except the "svn/front1/macl.project" while Bob will have access for "svn/front2" path except the "svn/front2/macl.project". These directories currently do not exist.
		
1. Now restart or reload apache service.
	```sudo service apache2 reload``

	> Set Repositories via MONDO Collaboration Scripts
	
		

##### Windows

Currently not supported

## Git

Currently not supported