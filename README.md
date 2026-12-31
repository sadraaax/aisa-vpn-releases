# AiSa VPN releases

This public repository provides the AiSa VPN installer, update manifest, license, and release downloads. Application source stays in the private source repository.

## Install or restore a Linux VPS

Install the latest server and admin panel on Ubuntu or Debian:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server
```

Restore a backup uploaded to `/root/aisa-server-backup.zip`:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server-restore /root/aisa-server-backup.zip
```

Keep backup files private; they contain account credentials and subscription links. Restore replaces the destination server's AiSa VPN data.

## فارسی

این مخزن عمومی، نصب‌کنندهٔ AiSa VPN، فایل به‌روزرسانی، مجوز و فایل‌های انتشار را ارائه می‌کند. کد منبع برنامه در مخزن خصوصی می‌ماند.

### نصب یا بازیابی VPS لینوکس

برای نصب آخرین نسخهٔ سرور و پنل روی Ubuntu یا Debian:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server
```

برای بازیابی بکاپی که در مسیر `/root/aisa-server-backup.zip` بارگذاری شده است:

```bash
curl -fsSL https://raw.githubusercontent.com/sadraaax/aisa-vpn-releases/main/install.sh | sudo bash -s -- server-restore /root/aisa-server-backup.zip
```

بکاپ شامل اطلاعات ورود و لینک اشتراک کاربران است؛ آن را محرمانه نگه دارید. بازیابی، داده‌های AiSa VPN سرور مقصد را جایگزین می‌کند.
