# Firewalld

A collection of custom firewalld service files.
To install: As root copy the relevant service file to `/etc/firewalld/services` directory.  
After you have copied the file into `/etc/firewalld/services` it takes about 5 seconds until the new service will be visible in firewalld. Some servers may require a restart of firewalld before the service becomes available:
```
sudo firewall-cmd --reload
```
You can check if the service is available by using the command:
```
firewall-cmd --get-services
```
Typically, the default zone is set to ‘public’, but you can check your active zone by typing:
```
firewall-cmd --get-active-zones
```
Then, add the chosen service to your active zone with the following command (the service name is the filename without the .xml extension - you can check that firewalld recognises the service by using the get-services command above):
```
sudo firewall-cmd --zone=public --add-service=tak-base
```
By default, the changes you make are temporary and will be lost after a reboot. To make the changes permanent, add the --permanent flag to the commands:
```
sudo firewall-cmd --permanent --zone=public --add-service=tak-base
```
After adding the services, you need to reload FirewallD to apply the changes:
```
sudo firewall-cmd --reload
```
To confirm that the services have been added correctly. To check the services enabled on your zone, use:
```
sudo firewall-cmd --zone=public --list-services
```
You should see `tak-base` in the list of allowed services.
