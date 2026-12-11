# المرحلة 2: مستودع Azure Blob

**الهدف:** تجهيز Resource Group وStorage Account وContainer على Azure، ثم إضافتها في Veeam كـ Object Storage Repository.

## الصور

### 1. البحث في بوابة Azure عن الخدمات

![البحث في بوابة Azure عن الخدمات](./24_Azure-Portal-Search.png)

### 2. مراجعة إنشاء Resource Group

![مراجعة إنشاء Resource Group](./25_Azure-Resource-Group-Review.png)

### 3. إعدادات Storage Account الأساسية (East US، Standard، LRS)

![إعدادات Storage Account الأساسية (East US، Standard، LRS)](./26_Azure-Storage-Account-Basics.png)

### 4. مراجعة إنشاء Storage Account

![مراجعة إنشاء Storage Account](./27_Azure-Storage-Account-Review.png)

### 5. مراجعة الوسوم (Tags) بما فيها تاريخ الحذف

![مراجعة الوسوم (Tags) بما فيها تاريخ الحذف](./28_Azure-Storage-Account-Tags.png)

### 6. إنشاء Container باسم backups

![إنشاء Container باسم backups](./29_Azure-Container-Creation.png)

### 7. اختيار مزود التخزين السحابي في Veeam

![اختيار مزود التخزين السحابي في Veeam](./31_Veeam-Hyperscalers.png)

### 8. اختيار Azure Blob Storage

![اختيار Azure Blob Storage](./32_Veeam-Azure-Storage-Types.png)

### 9. تسمية مستودع Azure-Blob

![تسمية مستودع Azure-Blob](./33_Azure-Blob-Repository-Name.png)

### 10. إعدادات الحاوية قبل ضبط الحد النهائي

![إعدادات الحاوية قبل ضبط الحد النهائي](./38_Azure-Container-Settings-Draft.png)

### 11. تحديد حد استهلاك التخزين السحابي (1 TB)

![تحديد حد استهلاك التخزين السحابي (1 TB)](./39_Azure-Container-1TB-Limit.png)

### 12. اختيار Mount Server لمستودع الـ Object Storage

![اختيار Mount Server لمستودع الـ Object Storage](./40_Azure-Mount-Server.png)

### 13. حفظ مستودع Azure Blob بنجاح

![حفظ مستودع Azure Blob بنجاح](./41_Azure-Repository-Saved.png)

