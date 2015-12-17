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
	
1. Create your LENS application based on this [tutorial](https://github.com/FTSRG/mondo-collab-framework/wiki/Offline---Lens) and place it on the server.

1. Copy the ```scripts folder``` of the repository to the server

1. Step into that folder

1. Configure ```config.properties``` file. An example setup can be found [here](https://github.com/FTSRG/mondo-collab-framework/blob/master/scripts/mondo-server-utils/svn/config.properties) 

	```
	JAVA_HOME=[points to the JAVA Home]
	URL='http://your.ip.address'
	SVN_PATH_OS=[this is the path to the root folder of your svn]
	SVN_PATH_URL=[this is the root path in the url which specifies] (in case of http://localhost/svn/front, write "svn")
	SVN_USER_OS=[this is the user associated to svn apache: #Apache2: www-data:www-data Apache: apache.apache]
	TEMP=[this is a path to a temporary directory that can be used by the framework. Note: give it enough rights]
	LENS_DIR=[this is the path where the lens is located]
	LENS_SCRIPT_NAME=run.sh [you don't have to modify this]
	LENS_SCRIPT=$LENS_DIR/$LENS_SCRIPT_NAME [you don't have to modify this]
	MODEL_EXTENSIONS=[Name the file extension that stores the models and associated to the lens]
	GOLD_REPO_NAME=[Name the gold repository]
	ADMIN_USER=[Username of the administrator who has enough rights to checkout and commit from/to the gold and any front repositories ]
	ADMIN_PWD=[Password of the administrator]
	ACCESS_CONTROL_PLUGIN=[Plugin project the stores the access control rules (this is a helper variable that can be reused later)]
	ACCESS_CONTROL_RULES=[Path to the MACL file in the repository]
	ACCESS_CONTROL_QUERIES=[Path to the EIQ file in the repository]
	```		 

1. Configure ```front_list.properties``` file. An example setup can be found [here](https://github.com/FTSRG/mondo-collab-framework/blob/master/scripts/mondo-server-utils/svn/front_list.properties)

	```FRONT_REPOS_NAME_WITH_ROLE="[front repo name]:[role who can access it] [another repo name]:[another role] ..."```
	
1. Create the repositories

	```.\create-repositories.sh config.properties front_list.properties```
	
	This will create all the repositories and copy the hook scripts into the repositories.

 1. Your server is ready
 
 > Additional scripts
 

##### Windows

Currently not supported

## Git

Currently not supported