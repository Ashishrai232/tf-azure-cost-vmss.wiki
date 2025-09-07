### A Virtual Machine Scale Set isn't just one resource. It's a collection of interconnected components. It needs a virtual network to live in, a subnet within that network, a network security group to define traffic rules, and finally, the scale set itself that depends on all of those things


hence we will use main.tf to orchestrate the flow of infra creation.

a general overview: 
_as we know before the creation of vmss , we need to create the above mentioned resources , hence we will identify network resources , they will be created and their outputs will be used when the execution goes to construct the vmss_

 