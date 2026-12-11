# 09 - Entire VM Restore

استرجاع SRV-DC كامل كـ VM جديد باسم SRV-DC-RESTORED على نفس الـ host (192.168.10.11) والـ datastore E-1 بـ Thin disk، واستغرق حوالي 11 دقيقة.

## الصور

### 1. Restore entire VM > VMware vSphere

![Restore entire VM > VMware vSphere](./01-restore-menu.png)

### 2. اختيار الـ backup

![اختيار الـ backup](./02-select-backup.png)

### 3. Restore Mode: new location

![Restore Mode: new location](./03-restore-mode.png)

### 4. اختيار الـ Host

![اختيار الـ Host](./04-host.png)

### 5. Datastore ونوع الـ disk (Thin)

![Datastore ونوع الـ disk (Thin)](./05-datastore-disk-type.png)

### 6. تغيير اسم الـ VM لـ SRV-DC-RESTORED

![تغيير اسم الـ VM لـ SRV-DC-RESTORED](./06-rename-vm.png)

### 7. Network mapping

![Network mapping](./07-network.png)

### 8. Summary

![Summary](./08-summary.png)

### 9. الـ restore شغال (13%)

![الـ restore شغال (13%)](./09-restore-in-progress.png)

### 10. الـ restore نجح

![الـ restore نجح](./10-restore-success.png)

