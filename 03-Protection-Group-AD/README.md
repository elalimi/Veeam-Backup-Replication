# 03 - Protection Group مربوطة بالـ Active Directory

Protection Group بتكتشف السيرفرات من الـ AD (lab.local) أوتوماتيك: FS01 وPROXY01 وREPO01 وVBR01، مع rescan يومي ومن غير تثبيت agents.

## الصور

### 1. أنواع الـ Protection Groups

![أنواع الـ Protection Groups](./01-group-types.png)

### 2. اسم الـ group (AD-Group) والـ description

![اسم الـ group (AD-Group) والـ description](./02-group-name.png)

### 3. تحديد الـ domain controller (SRV-DC.lab.local)

![تحديد الـ domain controller (SRV-DC.lab.local)](./03-specify-domain.png)

### 4. اختيار الـ Computers من الـ AD

![اختيار الـ Computers من الـ AD](./04-ad-objects.png)

### 5. Test Connection للسيرفرات

![Test Connection للسيرفرات](./06-test-connection.png)

### 6. Options: rescan يومي

![Options: rescan يومي](./07-options.png)

### 7. Apply

![Apply](./08-apply.png)

### 8. Summary

![Summary](./09-summary.png)

### 9. الـ Rescan نجح

![الـ Rescan نجح](./10-rescan-success.png)

### 10. الـ 4 سيرفرات Online جوه الـ group

![الـ 4 سيرفرات Online جوه الـ group](./11-servers-online.png)

