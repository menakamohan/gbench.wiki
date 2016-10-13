

**Pre-requisite 01:** The environment variable CLIENTS must be set and contain a space separated list of IPs or hostnames

To set the env. variable temporarily for the current shell and all the processes started from the current shell:

``` export CLIENTS=your-client-ip-01\ your-client-ip-02 #Spcae seperated list of IPs ```

**Pre-requisite 02:** The environment variable SERVERS must be set and contain a space separated list of IPs or hostnames

To set the env. variable temporarily for the current shell and all the processes started from the current shell:

``` export SERVERS=your-server-ip-01\ your-server-ip-02  #Spcae seperated list of IPs ```

**Pre-requisite 03:** The iozone config file must be stored in /root/clients.ioz. It also must have 4 threads per client.

The configuration file contains a series of records that look like this:

 ``` hostname   directory   iozone-pathname ```

Where hostname is a host name or IP address of a test driver machine that iozone can use, directory is the pathname of a directory to use within that host, and iozone-pathname is the full pathname of the iozone executable to use on that host. Be sure that every target host can resolve the hostname of host where the iozone command was run. All target hosts must permit password-less ssh access from the host running the command.

**Pre-requisite 04:** Download the [smallfile] (https://github.com/bengland2/smallfile) and save it under /root/smallfile. If you have git installed this step will be performed during execution.

**Pre-requisite 05:** You should have setup password-less ssh across the CLIENTS and SERVERS. To check the same, use
``` ssh root@yourclient_ip ```. If you're able to access root@yourclient_ip without the root password, you're all set.

**Pre-requisite 06:** sync-drop-caches.sh file should be copied to /root/sync-drop-caches.sh