# Introduction
This wiki entry provides a guide for running coal-sds as an end-to-end science data system. Note, to execute various commands, you may need to be _root_.

# Prerequisite(s)
Please ensure you have all of the [prerequisite software](https://github.com/capstone-coal/coal-sds/wiki/AWS-Environment) installed. In particular, you should now have an **unpacked coal-sds deployment** available on your filesystem at ```/usr/local/coal-sds-deploy```. The following documentation assumes you have executed a ```cd``` into that directory. The unpackaged coal-sds contents will look as follows
```
[ec2-user@ip-172-31-28-45 coal-sds-deploy]$ ls -al
total 56
drwxr-xr-x 14 root root 4096 Apr 16 02:12 .
drwxr-xr-x 14 root root 4096 Apr 16 02:12 ..
drwxrwxrwx  2 root root 4096 Apr 16 01:51 bin
drwxr-xr-x  7 root root 4096 Apr 16 02:12 crawler
drwxrwxrwx  7 root root 4096 Apr 16 02:07 data
drwxr-xr-x  4 root root 4096 Apr 16 02:12 extensions
drwxr-xr-x  8 root root 4096 Apr 16 02:12 filemgr
drwxrwxrwx  2 root root 4096 Apr 16 02:07 logs
drwxr-xr-x  8 root root 4096 Apr 16 02:12 pcs
drwxr-xr-x  5 root root 4096 Apr 16 02:12 pge
drwxr-xr-x  8 root root 4096 Apr 16 02:12 resmgr
drwxr-xr-x  3 root root 4096 Apr 16 02:12 solr
drwxrwxrwx 11 root root 4096 Apr 16 02:06 tomcat
drwxr-xr-x  8 root root 4096 Apr 16 02:12 workflow
```

# File Management
## OODT Documentation
Generally speaking, information on OODT File Management can be found [here](https://cwiki.apache.org/confluence/display/OODT/OODT+Filemgr+User+Guide). For the purpose of making this specific to COAL-SDS however, below provides a blueprint for basic file management within the SDS infrastructure.

## Important Configuration Files
Important files associated with the file manager include 
 * [filemgr.properties](https://github.com/capstone-coal/coal-sds/blob/master/filemgr/src/main/resources/etc/filemgr.properties) - basic properties for the file management service,
 * [product-types.xml](https://github.com/capstone-coal/coal-sds/blob/master/filemgr/src/main/resources/policy/oodt/product-types.xml) - XML descriptor for the type of files and metadata extraction functionality you wish to associate with the file management service.
The above files are already configured ready for deployment, so now you can start the filemgr service so that it (re-)reads the filemgr.properties and product-types.xml.

## Start the Filemgr Service
```
$ cd /usr/local/coal-sds-deploy/filemgr/bin
$ ./filemgr start
```
You may need to kill whichever process is running on port 9000 before this command will execute successfully otherwise you will encounter a _java.net.BindException: Address already in use (Bind failed)_ 

## Rebase
What have we configured?

 * A place to store your catalog, i.e. the database of metadata.
 * A place to store your ingested files, i.e. the repository.
 * The location of your policy directory for product specifications.
 * Your mime-types configuration file for file recognition.

Now is a good time to read about exactly [how coal-sds metadata is collected](https://cwiki.apache.org/confluence/display/OODT/OODT+Filemgr+User+Guide#OODTFilemgrUserGuide-Howmetadataiscollected?).

# 