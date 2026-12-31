# AiSa VPN releases

This public repository contains only the AiSa VPN installer, update manifest, license, and release downloads. The application source code remains in the private source repository.

## Install or restore a Linux VPS

Install the latest server and admin panel on Ubuntu or Debian:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server
```

After uploading a backup to `/root/aisa-server-backup.zip`, install and restore it with one command:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server-restore /root/aisa-server-backup.zip
```

The backup contains account credentials and private subscription links. Keep it private. Restore replaces the current AiSa VPN server data.

## فارسی

این مخزن عمومی فقط شامل نصب‌کنندهٔ AiSa VPN، فایل به‌روزرسانی، مجوز و فایل‌های انتشار است. کد منبع برنامه در مخزن خصوصی نگهداری می‌شود.

### نصب یا بازیابی VPS لینوکس

برای نصب آخرین نسخهٔ سرور و پنل روی Ubuntu یا Debian:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server
```

پس از بارگذاری فایل پشتیبان در مسیر `/root/aisa-server-backup.zip`، نصب و بازیابی را با یک فرمان انجام دهید:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server-restore /root/aisa-server-backup.zip
```

فایل پشتیبان شامل اطلاعات حساب و لینک‌های خصوصی کاربران است؛ آن را محرمانه نگه دارید. بازیابی، اطلاعات فعلی سرور AiSa VPN را جایگزین می‌کند.
