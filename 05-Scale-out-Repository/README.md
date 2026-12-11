# 05 - Scale-out Backup Repository

SOBR-PRODUCTION: بيجمع Backup Repository 1 (محلي، 200 GB) مع NAS-01 وNAS-02 (SMB، حوالي 49.9 GB لكل واحد) في Performance Tier واحد بسياسة Data locality. اتجهز كبنية قابلة للتوسع، والـ Backup Job الحالي مش بيكتب عليه.

## الصور

### 1. اسم الـ SOBR والـ description

![اسم الـ SOBR والـ description](./01-sobr-name.png)

### 2. Performance Tier فيها Backup Repository 1 بس

![Performance Tier فيها Backup Repository 1 بس](./02-tier-one-extent.png)

### 3. إضافة NAS-01 وNAS-02 كـ extents

![إضافة NAS-01 وNAS-02 كـ extents](./03-tier-three-extents.png)

### 4. Placement Policy: Data locality

![Placement Policy: Data locality](./04-placement-policy.png)

### 5. الـ SOBR اتعمل بنجاح

![الـ SOBR اتعمل بنجاح](./05-sobr-created.png)

### 6. الـ extents والمساحات

![الـ extents والمساحات](./06-extents-capacity.png)

