---
Author - ASHISH RAI 
---
I recently started working with Azure and Terraform, and one thing that really stood out to me is **Virtual Machine Scale Sets (VMSS)**.  Here’s a quick run-down based on what I learned by doing.

spoiler alert: the most fascinating part knowing vmss for me was VMSS uses a ***single load balancer*** with one public IP. All the VMs get added to the load balancer’s backend pool automatically. 

---

## What is VMSS ?

Imagine you need a bunch of VMs that are all exactly the same — same setup, same software, same configuration. Instead of creating each VM one by one (which is slow and boring), VMSS lets you manage them as a group.

So, VMSS is basically a way to tell Azure:  
*"Hey, I want this many copies of this VM setup, and please handle creating and deleting them as needed."*

 VMSS is like AWS Auto Scaling Groups if you’re familiar with those.

### How VMSS Is Different from Just Creating VMs Individually

When I first tried making multiple VMs with Terraform, I had to create a public IP and network interface for every single VM. 

With VMSS, you **don’t** have to do that manually. The scale set automatically handles all networking stuff — creating interfaces, assigning IPs, and cleaning up when VMs go away.

In Terraform, you set this up inside the `azurerm_linux_virtual_machine_scale_set` resource, using the `network_interface` block and `ip_configuration`. This defines how every VM in the set gets networked.

---

## Why to use vmss?

### 1. Automated Scaling  
One of the coolest things is that VMSS can **automatically add or remove VMs** based on demand. No more guessing how many VMs you need during traffic spikes — VMSS scales up and down for you.

### 2. Health Monitoring  
VMSS watches the health of each VM. If a VM stops working, it can automatically kill it and spin up a fresh one. This saved me a lot of manual troubleshooting time.

### 3. Easier Updates  
Updating tons of VMs one by one is a pain. VMSS lets you push updates to the whole group at once — way less headache.

### 4. Built-in Load Balancing  
Instead of assigning a public IP to every VM (which is a bad idea), VMSS uses a **single load balancer** with one public IP. All the VMs get added to the load balancer’s backend pool automatically.  
That means:  
- Users connect to one IP  
- Traffic gets spread across all healthy VMs  
- If one VM goes down, the others keep working — super reliable!

### 5. Automate Setup on Every VM  
You can give every new VM a script to run at startup (using `user_data` in Terraform). I used this to automatically install Apache and set up a simple web page every time a VM starts — super handy!

---

## What I Took Away

VMSS with Terraform really changed how I think about managing VMs in Azure. It saves me from doing repetitive stuff, keeps my apps running smoothly, and helps me handle growth without breaking a sweat.

If you’re starting out with Azure VMs and need something that can scale and stay reliable, I definitely recommend checking out VMSS. It’s been a game changer for me!

---

*Hope this helps you avoid some of the  mistakes I made!* 