# المرحلة 1: المستودعات المحلية والشبكية

**الهدف:** إعداد أربعة مستودعات داخل البنية المحلية: IRON_VAULT على سيرفر Veeam (VBR01)، وbackup-01 على سيرفر منفصل (REPO01)، ومشاركتا SMB: NAS-01 وNAS-02 على REPO01.

## الصور

### 1. أنواع المستودعات المتاحة عند إضافة Backup Repository

![أنواع المستودعات المتاحة عند إضافة Backup Repository](./01_Add-Repository-Types.png)

### 2. اختيار نوع نظام التشغيل للتخزين المرتبط مباشرة بالسيرفر

![اختيار نوع نظام التشغيل للتخزين المرتبط مباشرة بالسيرفر](./02_Direct-Attached-Storage.png)

### 3. تسمية مستودع IRON_VAULT

![تسمية مستودع IRON_VAULT](./04_IRON-VAULT-Name.png)

### 4. مسار المستودع G:\IRON_VAULT وحد المهام المتزامنة

![مسار المستودع G:\IRON_VAULT وحد المهام المتزامنة](./05_IRON-VAULT-Path.png)

### 5. تطبيق الإعدادات وتسجيل مكونات Veeam على VBR01

![تطبيق الإعدادات وتسجيل مكونات Veeam على VBR01](./06_IRON-VAULT-Apply.png)

### 6. ملخص إنشاء مستودع IRON_VAULT

![ملخص إنشاء مستودع IRON_VAULT](./07_IRON-VAULT-Summary.png)

### 7. تسمية مستودع backup-01

![تسمية مستودع backup-01](./08_backup-01-Name.png)

### 8. إضافة سيرفر REPO01 كـ Managed Server

![إضافة سيرفر REPO01 كـ Managed Server](./09_REPO01-Add-Windows-Server.png)

### 9. اختيار سيرفر المستودع والـ Volume

![اختيار سيرفر المستودع والـ Volume](./10_REPO01-Select-Volume.png)

### 10. مسار المستودع G:\Backup-01 على REPO01

![مسار المستودع G:\Backup-01 على REPO01](./11_backup-01-Path.png)

### 11. تطبيق إعدادات مستودع backup-01

![تطبيق إعدادات مستودع backup-01](./12_backup-01-Apply.png)

### 12. اختيار نوع المشاركة الشبكية (NFS أو SMB)

![اختيار نوع المشاركة الشبكية (NFS أو SMB)](./13_NAS-Share-Types.png)

### 13. تسمية مستودع NAS-01

![تسمية مستودع NAS-01](./14_NAS-01-Name.png)

### 14. مسار \\REPO01\NAS-01 وإعدادات التحكم في الحمل

![مسار \\REPO01\NAS-01 وإعدادات التحكم في الحمل](./16_NAS-01-Repository-Settings.png)

### 15. ملخص إنشاء مستودع NAS-01

![ملخص إنشاء مستودع NAS-01](./17_NAS-01-Summary.png)

### 16. تسمية مستودع NAS-02

![تسمية مستودع NAS-02](./18_NAS-02-Name.png)

### 17. مسار \\REPO01\NAS-02 وإعدادات التحكم في الحمل

![مسار \\REPO01\NAS-02 وإعدادات التحكم في الحمل](./20_NAS-02-Repository-Settings.png)

### 18. تطبيق إعدادات مستودع NAS-02

![تطبيق إعدادات مستودع NAS-02](./21_NAS-02-Apply.png)

### 19. ملخص إنشاء مستودع NAS-02

![ملخص إنشاء مستودع NAS-02](./22_NAS-02-Summary.png)

