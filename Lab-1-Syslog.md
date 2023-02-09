

## Creating a Syslog Server:

Install the Rsyslog software on the machine that will serve as the Syslog Server:

`sudo apt-get update`
`sudo apt-get install rsyslog`


Configure the Rsyslog Server to listen on the standard syslog port (UDP 514) by adding the following line to the end of the /etc/rsyslog.conf file:

`$ModLoad imudp`
`$UDPServerRun 514`

Configure the Rsyslog Server to store log messages in a specified location, such as a file, by adding the following lines to the end of the /etc/rsyslog.conf file:

`$template SyslogFile,"/var/log/syslog/%hostname%.log"
*.* ?SyslogFile`

Restart the Rsyslog Server service to apply the changes:

`sudo service rsyslog restart`

## Creating a Syslog Client:

Install the Rsyslog software on the machine that will serve as the Syslog Client:

`sudo apt-get update`
`sudo apt-get install rsyslog`

Configure the Rsyslog Client to send log messages to the IP address of the Syslog Server on port UDP 514 by adding the following line to the end of the /etc/rsyslog.conf file:

 `@<syslog-server-ip>:514`

Restart the Rsyslog CLient service to apply the changes:

`sudo service rsyslog restart`



