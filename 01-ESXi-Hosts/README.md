# 01 - إضافة الـ ESXi Hosts

ربط Veeam بـ ESXi hosts (192.168.10.11 و 192.168.10.12) كـ standalone hosts عشان يكتشف الـ VMs ويعمل عليها backup.

## الصور

### 1. اختيار نوع السيرفر في Add Server

![اختيار نوع السيرفر في Add Server](./01-add-server-types.png)

### 2. اختيار VMware vSphere (vCenter أو ESXi مباشر)

![اختيار VMware vSphere (vCenter أو ESXi مباشر)](./02-vsphere-option.png)

### 3. اسم الـ host الأول 192.168.10.11 والـ description

![اسم الـ host الأول 192.168.10.11 والـ description](./03-host1-name.png)

### 4. نجاح إضافة الـ host الأول وظهوره تحت Standalone Hosts

![نجاح إضافة الـ host الأول وظهوره تحت Standalone Hosts](./04-host1-apply.png)

### 5. إضافة الـ host التاني 192.168.10.12

![إضافة الـ host التاني 192.168.10.12](./05-host2-name.png)

### 6. نجاح إضافة الـ host التاني

![نجاح إضافة الـ host التاني](./06-host2-apply.png)

