## todo 11,12,13,14,3

| Requirement     | Description | Test  |
| ----------------| ----------- | --------- |
| 1               | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1| [milestone 1 video](https://drive.google.com/file/d/1T8gJ3tBwQURR1fdLhkXLoaZ1A89C6VR9/view) |
| 2           | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [milestone 2 video](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view) |
| 3              | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [milestone 2 video](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view) |
| 4             | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook. | [milestone 2 video](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view)|
| 5         | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [milestone 1 video](https://drive.google.com/file/d/1T8gJ3tBwQURR1fdLhkXLoaZ1A89C6VR9/view) [milestone 2 video](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)| |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | | 
| 10| Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | |
| 11| Use Ansible to install an apt-package.| |
| 12|Use Ansible to install a yum package. | |
| 13|Use Ansible to add a new Linux local user can be an SSH user or one with a password.| |
| 14| Use Ansible to add a new Windows domain user. | |

## Test 1

pass

## Test 2

pass

## Test 3

pass

## Test 4

passs

## Test 5

pass

## Test 6

pass

## Test 7

pass

## Test 8

pass

## Test 9

pass

## Test 10

pass

## Test 11

pass

## Test 12

pass

## Test 13

To demonstrate that ansible was used to create a new Linux local user can be an SSH user or one with a password, the following playbook was ran. 

![create_linux_user-syntax](https://user-images.githubusercontent.com/61421800/116488470-7351ce80-a860-11eb-9764-127baf4ce163.PNG)

To run the playbook the following command was used

```
ansible-playbook -i inventory.txt roles/create_linux_users.yml -u deployer -K
```

The screenshot is a result of the playbook running. This is the expected and successful result.

![create_linux_user-run](https://user-images.githubusercontent.com/61421800/116488467-72b93800-a860-11eb-96fc-738440676619.PNG)

To prove the users have been created, both the `ansible-ssh` and `ansible` user can be logged in from mgmt02

![ssh-ansible](https://user-images.githubusercontent.com/61421800/116495409-d3e90780-a870-11eb-9f16-8a40821638ab.PNG)
![ansible-ssh-docker](https://user-images.githubusercontent.com/61421800/116495412-d5b2cb00-a870-11eb-9d93-b13ccbef3a2e.PNG)

**need to add ssh with ansible-ssh**

## Test 14
![create-windows-user](https://user-images.githubusercontent.com/61421800/116138616-080ecd80-a6a3-11eb-9135-6b285a7ff23d.PNG)

Before running the playbook run the commands
```
eval $(ssh-agent)
ssh-add -t 14400
```
Now the playbook can be run with the command
```
ansible-playbook -i inventory.txt roles/create_windows_domain_user.yml --ask-pass
```
![create-windows-user-run](https://user-images.githubusercontent.com/61421800/116139483-0c87b600-a6a4-11eb-91ba-81ceb7ff3188.PNG)


![ansible-user-windows](https://user-images.githubusercontent.com/61421800/116496045-2545c680-a872-11eb-91f2-dfde4412a6cc.PNG)