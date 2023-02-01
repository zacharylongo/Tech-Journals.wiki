<html>
<head>
***Tech Journal: Updating VyOS Password, SSH Key-based Authentication, and Rsyslog Configuration***
</head>
<body>
<h1>Updating VyOS Password</h1>
<p>To change the password in VyOS, log in to the system using the current username and password. Then enter the following command in the CLI:</p>
<pre>
set system login user USERNAME password PASSWORD
</pre>
<p>Replace "USERNAME" with the appropriate username and "PASSWORD" with the desired password. After entering the command, commit the changes with the following command:</p>
<pre>
commit and save
</pre>
<h1>SSH Key-based Authentication</h1>
<p>To set up SSH key-based authentication from mgmt01 to at least web01 or log01, follow these steps:</p>
<ol>
  <li>Generate a new SSH key pair on mgmt01 using the following command:</li>
  <pre>
  ssh-keygen -t rsa
  </pre>
  <li>Copy the public key to web01 or log01 by running the following command on mgmt01:</li>
  <pre>
  ssh-copy-id USERNAME@web01
  </pre>
  <li>Replace "USERNAME" with the appropriate username on web01 or log01.</li>
  <li>Test the key-based authentication by running the following command on mgmt01:</li>
  <pre>
  ssh USERNAME@web01
  </pre>
</ol>
<h1>Logging Authpriv Messages on Linux Systems</h1>
<p>In Linux systems, the "authpriv" facility is used to log messages related to authentication and security-related events. To log these messages, edit the Rsyslog configuration file (usually located at /etc/rsyslog.conf) and add the following line:</p>
<pre>
authpriv.*     /var/log/secure
</pre>
<p>This will log all messages with the "authpriv" facility to the "/var/log/secure" file. Restart the Rsyslog service for the changes to take effect.</p>
<h1>Rsyslog Configuration</h1>
<h2>Drop-In File Configuration on the Server</h2>
<p>Rsyslog allows for flexible configuration through the use of drop-in files. To create a drop-in file, create a new file in the "/etc/rsyslog.d" directory with the ".conf" extension. In the new file, add the desired configuration changes, such as forwarding events to a remote syslog server or filtering events based on severity level. The changes in the drop-in file will be automatically applied by Rsyslog without the need to modify the main configuration file.</p>
<h2>Web01 Client Configuration</h2>
<p>To configure the web01 client to forward authentication events to a remote syslog server, add the following lines to a drop-in file in "/etc/rsyslog.d" on the web01 client:</p>
<pre>
$template RemoteLogs,"%fromhost% %syslogtag%%msg%"
authpriv.* @REMOTE_SYSLOG_SERVER