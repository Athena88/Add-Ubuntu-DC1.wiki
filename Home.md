Welcome to the Add-Ubuntu-DC1 wiki!


Create User account 
http://www.mustbegeek.com/create-user-account-in-server-2012-domain-controller/

You tube: https://www.youtube.com/watch?v=_F0pbnLrKAs

a. add ubuntu client on windows server 2012-domain-controller
sudo apt-get install likewise-open-gui
/etc/nssswitch.conf
hosts:  files dns 
save
nano /etc/lightdm/lightdm.conf
type greeter=hide-users=true
save
Open Application on Dashboard, you need to see the Active Directory
Open it
Take note that need to be a member of sudoer
Add Domain name


https://www.youtube.com/watch?v=eRtT_C6KBJs