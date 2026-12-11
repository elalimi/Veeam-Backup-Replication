# 04 - إعداد الـ Backup Proxy

إعداد PROXY01 (192.168.10.30) كـ VMware Backup Proxy بوضع Virtual Appliance (HotAdd)، وتثبيت VMware VDDK.

## الصور

### 1. أنواع الـ Backup Proxy

![أنواع الـ Backup Proxy](./01-proxy-types.png)

### 2. إضافة 192.168.10.30 كـ Windows server والـ description

![إضافة 192.168.10.30 كـ Windows server والـ description](./02-windows-server-name.png)

### 3. Apply: تثبيت الـ components

![Apply: تثبيت الـ components](./04-apply-packages.png)

### 4. Summary للسيرفر

![Summary للسيرفر](./05-server-summary.png)

### 5. إعداد الـ VMware Proxy بوضع Virtual appliance

![إعداد الـ VMware Proxy بوضع Virtual appliance](./06-proxy-config.png)

### 6. Connected Datastores (Manual selection)

![Connected Datastores (Manual selection)](./07-connected-datastores.png)

### 7. ضبط Max concurrent tasks على 1

![ضبط Max concurrent tasks على 1](./08-max-tasks-1.png)

### 8. Review: تثبيت VMware VDDK

![Review: تثبيت VMware VDDK](./09-review-vddk.png)

### 9. اتعمل الـ proxy بنجاح

![اتعمل الـ proxy بنجاح](./10-proxy-created.png)

