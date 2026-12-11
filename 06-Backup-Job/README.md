# 06 - إنشاء الـ Backup Job

Backup Job يومي لـ SRV-DC باسم JOB-AD-DC01-DAILY-BACKUP: proxy 192.168.10.30، repository اسمه IRON-VAULT، retention لمدة 7 أيام مع GFS (4 أسابيع و12 شهر و10 سنين)، وapplication-aware processing.

## الصور

### 1. Backup Job > Virtual machine > VMware vSphere

![Backup Job > Virtual machine > VMware vSphere](./01-job-menu.png)

### 2. اسم الـ job والـ description

![اسم الـ job والـ description](./02-job-name.png)

### 3. اختيار الـ VM من الـ hosts

![اختيار الـ VM من الـ hosts](./03-add-objects.png)

### 4. SRV-DC اتضاف للـ job (41.9 GB)

![SRV-DC اتضاف للـ job (41.9 GB)](./04-vm-selected.png)

### 5. اختيار الـ proxy 192.168.10.30

![اختيار الـ proxy 192.168.10.30](./05-proxy-selection.png)

### 6. Storage: الـ repository وRetention وإعدادات GFS

![Storage: الـ repository وRetention وإعدادات GFS](./06-storage-gfs.png)

### 7. Guest Processing: application-aware

![Guest Processing: application-aware](./07-guest-processing.png)

### 8. Schedule والـ Backup Window

![Schedule والـ Backup Window](./08-schedule.png)

### 9. Summary والـ PowerShell cmdlet

![Summary والـ PowerShell cmdlet](./09-job-summary.png)

