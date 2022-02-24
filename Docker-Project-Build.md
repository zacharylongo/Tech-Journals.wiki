STEPS OF OPERATION / BUILD VIDEO REPLACEMENT

1.	Open MGMT01 clone on local box/Docker01 clone
2.	SSH into Docker01 from MGMT using script made for “Git + Linux SSH”
3.	Use Rancher’s “execute” command to start the container labeled “Longo Tracker”
4.	Container only includes the executable for “Longotracker” and “Longotracker.sh”
5.	(in the background) Longotracker then communicates with Longo Home network to check tile location data.
6.	(in the background) Longotracker then complies tile data and divides it as follows:
