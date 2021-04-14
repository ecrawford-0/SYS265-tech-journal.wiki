# Creating, deleting, and moving OUs and items with gui and powershell 

## Machines used
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| mgmt01-emily|  10.0.5.10/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |
| ad01-emily|  10.0.5.5/24 | 10.0.5.2 | 10.0.5.5| emily.local| 


In Windows, Active Directory Organizational Units or OUs can be very useful and can be used with group policies. There are two ways to create an OU that is with the gui or with powershell commands. 

## gui
To create an OU, on mgmt01 right-click ad01 and select Active Users and Computers. Under the domain, right-click and select new, finally select Organizational Unit.

![tech-journal-0](https://user-images.githubusercontent.com/61421800/114643552-e0cbff80-9ca3-11eb-9375-189fbbba2349.PNG)


Give the OU a name, also notice that by default the organization unit is protected from accidental deletion. This will prevent the OU from being deleted, so if the OU will only exist for a limited time, then uncheck the box. If the OU is very important, then leave it so it can't be accidently deleted.

![tech-journal-01](https://user-images.githubusercontent.com/61421800/114643663-1d97f680-9ca4-11eb-9fa0-9a8f4d31532d.PNG)

## powershell   

While using the gui in windows is very nice as it is easy to understand, it can be a little slow and so I used a powershell to automate the process of creating OUs. To create an OU with powershell use the `New-ADDOrganizationalUnit` command 

```
New-ADDOrganizationalUnit -Name "[name of OU]" -Path "[path of the OU]"
```
![1 (2)](https://user-images.githubusercontent.com/61421800/114651730-7ff7f380-9cb2-11eb-9681-823f6cfaf0b9.PNG)

Now to move objects from one OU to another use the `Move-ADObject` command, but first to determine the path of an object. If the object is a user, such as the regular domain user, `emily.crawford` use the following command 

```
Get-User [enter username here]
```

![techjournal-3](https://user-images.githubusercontent.com/61421800/114651389-df093880-9cb1-11eb-9de3-0c672c059682.PNG)

If the object is a computer run the command 

```
Get-ADComputer -Filter 'Name -like"[enter computer name]"'
```

![techjournal-2](https://user-images.githubusercontent.com/61421800/114651385-dca6de80-9cb1-11eb-83bb-4df063a2e5a5.PNG)

To move the object run the command

```
Move-ADObject -Identity="[enter the information from DistinguishedName]" -TargetPath "[Enter the target path]"
```

![1 (3)](https://user-images.githubusercontent.com/61421800/114652298-981c4280-9cb3-11eb-8872-7743514db363.PNG)


To delete an OU with powershell run the command

```
Remove-ADOrganizationalUnit -Identity "[enter the information from DistinguishedName]"  
```

![1 (4)](https://user-images.githubusercontent.com/61421800/114652441-e03b6500-9cb3-11eb-81b6-68db56eaeba1.PNG)
