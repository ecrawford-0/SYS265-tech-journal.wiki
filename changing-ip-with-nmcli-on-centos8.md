## How to change a static ip address for centos8 using nmcli

Nmcli is a command-line tool which can control the NetworkManager as well as reporting connection and network status. On Centos8, to configure a static ip address can be changed. In this case I wanted to change the ip address for the machine ansible2 from 10.0.5.92/24 to 10.0.5.234/24. 
To modify the ip address, I first ran the command: 

```
sudo nmcli con mod ens192 ipv4.address 10.0.5.234/24
```
In the command above I am modifying the connection on the interface ens192, I am specifically modifying the ipv4 address and the new address will be 10.0.5.234. In the command `con` is short for connection, and `mod` is short for modify. 

To save the changes restart NetworkManager with the command:
```
sudo systemctl restart NetworkManager
```

Check the ip address changed with the command:
```
ip a
```

If the address didn't change, try running the command 
```
nmcli con up ens192
```

Note:If you run the command over an ssh connection, it may break the connection and you might need to log back in. Also make sure, if dns is being used to updated the records manually!
