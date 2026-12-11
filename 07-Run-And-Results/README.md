# 07 - تشغيل الـ Job والنتايج

تشغيل الـ job: Full backup لـ 40 GB في 14:17 دقيقة، وبعدها Incremental نقل 168 MB بس بفضل Changed Block Tracking.

## الصور

### 1. Veeam Temporary Snapshot على الـ ESXi أثناء الـ job

![Veeam Temporary Snapshot على الـ ESXi أثناء الـ job](./01-esxi-temp-snapshot.png)

### 2. نتيجة الـ Full backup

![نتيجة الـ Full backup](./02-full-backup.png)

### 3. ملفات اختبار على SRV-DC (79 ملف) قبل الـ Incremental

![ملفات اختبار على SRV-DC (79 ملف) قبل الـ Incremental](./03-test-files.png)

### 4. نتيجة الـ Incremental

![نتيجة الـ Incremental](./04-incremental-backup.png)

