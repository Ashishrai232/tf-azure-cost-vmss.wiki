Author - ASHISH RAI
### before creating a vmss , let us understand the basic terraform structure of virtual machine :
The core resources needed for an Azure VM with a private IP address include:
1. Resource Group: This is the container where all related Azure resources for the VM will reside. It's essential for organizing and managing the lifecycle of your Azure infrastructure.
2. Virtual Network (VNet): This provides the networking backbone for your VM, allowing it to communicate with other resources securely within Azure.
3. Subnet: A subdivision of the virtual network, where the VM's network interface will be placed.
4. Network Interface: This component is attached to the VM and enables it to have an IP address, allowing it to connect to the virtual network and, consequently, the internet (if configured with a public IP).
5. Azure RM Linux Virtual Machine: This is the actual virtual machine resource. The sources specifically recommend using azurerm_linux_virtual_machine over the older azurerm_virtual_machine due to it being deprecated


## use the below command to have a quick lookup for the valid images for vm in the terminal 
```
az vm image list
```
<img width="1169" height="722" alt="image" src="https://github.com/user-attachments/assets/140f9a9e-64e4-45ff-a12f-34726be30246" />

### here below is a flowchart:
<img width="1214" height="742" alt="image" src="https://github.com/user-attachments/assets/2c03992e-d8fb-4725-a594-c25a0089cef0" />

I hope this wiki helps you understand about the creation of vm.


