تغییر نوع vpn ها یه هم دیگه:

تبدیل faketcp به udp:
  وارد سرور ایرانی که میخوایم دامنه مورد نظر را تغییر بدیم میشیم و کد زیر را میزنیم:

  ```
sudo nano /etc/systemd/system/tcp-domain-udp2raw.service
```
ومیریم سرور خارج در آی پی خارج هم دستور زیر رو میزنیم:

```
sudo systemctl status tcp-udp2raw-udp2raw.service
```
ممکنه یک   udp2raw   داشته باشه یا دوتا مطمعم میشیم که وضعت فعاله هم در ایران هم در خارج بعد وارد دسترر زیر میشم در خارج و مطمعن میشیم که وضعیت dead شده 

```
sudo systemctl stop tcp-udp2raw-udp2raw.service
sudo systemctl disable tcp-udp2raw-udp2raw.service
sudo systemctl status tcp-udp2raw-udp2raw.service 
```

سپس سریع تانل udp2raw رو مجددا نصب میکنیم و پورت ها رو از سرور ایران برمیداریم

بعد از نصب تانل روی سرور خارج در سررور ایران میرویم و یک فایل udp2raw  از دامنه دیگه کپی میکنیم میزاریم توی این دامنه جدید و فقط پرت ها و آی پی رو تغییر میدیم و ذخیره میکنیم

```
sudo nano /etc/systemd/system/tcp-domain-udp2raw.service
sudo systemctl daemon-reload
sudo systemctl restart tcp-doman-udp2raw,service
```


