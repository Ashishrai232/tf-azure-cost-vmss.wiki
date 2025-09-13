## Author

**ASHISH RAI**  
[LinkedIn Profile](https://www.linkedin.com/in/ashish-rai-devops/)

---

Hey there! If you're just starting out with Azure and Terraform (or similar tools), you might run into some issues that can be confusing. I've put together some common mistakes I made early on and tips to help you avoid them. Hopefully, this saves you some headaches!

---

## 1. Deprecated Resources (Like `azurerm_virtual_machine`)

Sometimes, Azure or Terraform updates and stops supporting some resources. For example, `azurerm_virtual_machine` is getting deprecated. If you see errors about this, don’t panic!

**What to do:**

- Carefully read the error message.
- Check the Azure documentation for deprecated resources.
- Usually, there’s a new resource you should use instead.
- Update your code to switch to the new resource to avoid problems later.

---

## 2. Always Read the Documentation

This one might sound obvious, but reading the documentation for the resources you're using is super important. The docs usually have:

- Important notes
- Examples of how to use things
- Warnings about things that might cause issues

Taking time to read these helps you understand what you’re doing and avoid common mistakes.

---

## 3. Use Clear and Meaningful Names for Your Resources

When you create resources like virtual machines, storage accounts, or networks, give them names that make sense for your project.

Why?

- It makes your code easier to understand.
- When you come back later (or someone else looks at it), you’ll know what each resource is for.
  
Example: Instead of `vm1`, name it `webserver-prod` or something descriptive.

---

## 4. Choosing Between Static and Dynamic Public IP Addresses

When you add a public IP address, you can choose between:

- **Static**: The IP stays the same forever.
- **Dynamic**: The IP can change if the resource restarts.

If you want your IP address to stay the same (for example, if you have a website or API that clients connect to), always choose **static**. If you pick dynamic, the IP might change unexpectedly and cause connection problems.

---

## 5. Keep Your Operating System Images Updated

When you create virtual machines, you pick an OS image. It's best to:

- Use the latest supported versions, like **Ubuntu Server 24.04 LTS** or newer.
- Avoid old or unsupported images that might have security issues or bugs.

You can use this command to see the available images:

```bash
az vm image list --all --output table