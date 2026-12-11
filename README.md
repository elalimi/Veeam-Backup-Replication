# Veeam Backup & Replication Lab

لاب عملي لتعلم Veeam Backup & Replication على موارد محدودة، بيغطي بناء الـ Backup Infrastructure وتنفيذ دورة Backup & Recovery على Domain Controller، مع توثيق كل خطوة بصور حقيقية.

## البيئة
| المكون | الدور |
|---|---|
| ESXi Hosts (192.168.10.11 و192.168.10.12) | استضافة الـ Virtual Machines |
| SRV-DC | Domain Controller للدومين lab.local |
| VBR01 | Veeam Backup Server (مستودع IRON-VAULT) |
| REPO01 | Repository Server (مستودع backup-01 ومشاركتا SMB: NAS-01 وNAS-02) |
| PROXY01 | VMware Backup Proxy بوضع HotAdd |

## محتويات الـ Repository
| الجزء | الوصف | عدد الصور |
|---|---|---|
| [الجزء الأول: Backup Repositories](./01-Backup-Repositories) | Local وSMB وAzure Blob Repositories | 34 |
| [الجزء الثاني: Backup & Recovery](./02-Backup-and-Recovery) | Infrastructure وSOBR وBackup Job وFile-Level وEntire VM Restore | 67 |

### الجزء الأول
| المرحلة | عدد الصور |
|---|---|
| [`01-On-Premises-Repositories`](./01-Backup-Repositories/01-On-Premises-Repositories) | 19 |
| [`02-Azure-Blob-Repository`](./01-Backup-Repositories/02-Azure-Blob-Repository) | 13 |
| [`03-Result-and-Cleanup`](./01-Backup-Repositories/03-Result-and-Cleanup) | 2 |

### الجزء الثاني
| المرحلة | عدد الصور |
|---|---|
| [`00-Lab-Overview`](./02-Backup-and-Recovery/00-Lab-Overview) | 2 |
| [`01-ESXi-Hosts`](./02-Backup-and-Recovery/01-ESXi-Hosts) | 6 |
| [`02-HyperV-Host`](./02-Backup-and-Recovery/02-HyperV-Host) | 4 |
| [`03-Protection-Group-AD`](./02-Backup-and-Recovery/03-Protection-Group-AD) | 10 |
| [`04-Backup-Proxy`](./02-Backup-and-Recovery/04-Backup-Proxy) | 9 |
| [`05-Scale-out-Repository`](./02-Backup-and-Recovery/05-Scale-out-Repository) | 6 |
| [`06-Backup-Job`](./02-Backup-and-Recovery/06-Backup-Job) | 9 |
| [`07-Run-And-Results`](./02-Backup-and-Recovery/07-Run-And-Results) | 4 |
| [`08-Restore-File-Level`](./02-Backup-and-Recovery/08-Restore-File-Level) | 3 |
| [`09-Restore-Entire-VM`](./02-Backup-and-Recovery/09-Restore-Entire-VM) | 10 |
| [`10-Verification`](./02-Backup-and-Recovery/10-Verification) | 4 |

## أهم النتائج
- أول Full Backup: حوالي 40 GB في 14 دقيقة.
- Incremental Backup: نقل حوالي 168 MB فقط بفضل Changed Block Tracking (CBT).
- Entire VM Restore للـ Domain Controller كنسخة جديدة (SRV-DC-RESTORED) في حوالي 11 دقيقة، مع التحقق من Active Directory والـ Domain Computers والاتصال بالشبكة.

## نطاق التجربة
- الـ Backup Job كتب على Local Repository، وSOBR اتجهز كبنية قابلة للتوسع.
- لم يتم تطبيق Backup Copy أو Immutability بعد، ولا يوجد Backup Job على الـ Hyper-V Host (أُضيف للـ Inventory فقط)، فقاعدة 3-2-1-1-0 غير مكتملة.
- تجربة Azure Blob كانت مؤقتة، وتم حذف موارد Azure بعد الانتهاء لتجنب أي تكلفة.

## الخصوصية
تم تمويه البريد الإلكتروني واسم المستخدم في صور الـ Azure وصور الـ ESXi، واستبعاد صور شاشات بيانات الاعتماد.
