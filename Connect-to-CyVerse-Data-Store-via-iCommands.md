#### Connect to the CyVerse Data Store via iCommands

Official instructions from CyVerse [available here](https://pods.iplantcollaborative.org/wiki/x/wIpm).
**Note**: In the steps below, please substitute the string `vivek` with your CyVerse username.

 ```
#### Go through first-time initialization of iRODS environment
$ iinit
Enter the host name (DNS) of the server to connect to:data.iplantcollaborative.org
Enter the port number:1247
Enter your irods user name:vivek
Enter your irods zone:iplant
Those values will be added to your environment file (for use by other i-commands) if the login succeeds.
Enter your current iRODS password:
$ ipwd
/iplant/home/vivek
 ```
 If you see an output from the `ipwd` command, the iRODS environemnt initialization was successful.  
 **Please note**: This step needs to be completed only one-time, or after changing configuration.
