# OSquery

## Video Breakdown:

**(This is not viewable if you happen to stumble upon this)**

https://drive.google.com/file/d/1xGBl9SphdpdessbUvM7LlsM7IFn7NdP4/view?usp=share_link

## Installation and Config:

### Order of operations

1. Install OSquery (In this case Web01)
2. Create </etc/osquery/osquery.conf>
3. Activate it in Wazuh Modules

## Pre-reqs

### Client

OSquery must be allowed through firewall (Wasn't needed in our case)

### Wazuh:

On Wazuh: Go to Settings > Modules and enable OSquery. I should be under Threat Detection and Reponse enable Osquery:
![image](https://user-images.githubusercontent.com/71234688/223907883-3f855e84-ee7e-4807-b94d-d0afc519594b.png)

## Installation of OSquery Client on Web01:

```
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum install yum-utils -y
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery -y 
```

## Client Configuration

Copy this example config into </etc/osquery/osquery.conf> This will create a scheduled query to snatch the systems hostname,cou, and memory once every minute. This should provide a good test to ensure that the system is running smoothly.

```
{
    "options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },
    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 60
        },
    "processes_binding_to_ports": {
        "query": "SELECT DISTINCT process.name, listening.port, listening.address, process.pid FROM processes AS process JOIN listening_ports AS listening ON process.pid = listening.pid;",
        "interval": 60
        }
    }
}

```
## Wazuh Config:

Next, you must enable the osquery module adding the following to the groups `agents.conf` file in Wazuh. 

_(After saving, restart the Wazuh Agent)_


![image](https://user-images.githubusercontent.com/71234688/223908403-feacc6b5-9c3f-401f-955f-7e0eb5f17d7b.png)

```
    <wodle name="osquery">
        <disabled>no</disabled>
        <run_daemon>yes</run_daemon>
        <bin_path>/usr/bin</bin_path>
        <log_path>/var/log/osquery/osqueryd.results.log</log_path>
        <config_path>/etc/osquery/osquery.conf</config_path>
        <add_labels>no</add_labels>
    </wodle>
```
![image](https://user-images.githubusercontent.com/71234688/223908442-ea88a2ab-711a-45e1-b806-2fd2dc7115f0.png)

##  Output:

If you navigate to <Modules > OSquery > Events you'll be able to see security events begin to appear. 

![image](https://user-images.githubusercontent.com/71234688/223909099-7a2a0a4b-e8cf-4636-b69b-5be945203f81.png)



## Sources:

* https://www.osquery.io/
* https://github.com/osquery/osquery
* https://osquery.readthedocs.io/en/stable/introduction/sql/
* https://orbital.amp.cisco.com/help/what-is-osquery/


