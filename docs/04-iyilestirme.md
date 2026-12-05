# 4. İyileştirme ve Yeniden Test

## 4.1 Hedef erişim politikası

Düzeltmeden önce sistemin nasıl davranması gerektiği belirlendi:

| Kimlik | public | arsiv | ozel |
|---|---|---|---|
| Anonim | ❌ | ❌ | ❌ |
| smbuser1 (smbgrup) | oku + yaz | oku | oku + yaz |
| smbuser2 | oku | oku | ❌ |

## 4.2 Dosya sistemi katmanı

```
sudo rm /srv/samba/public/test_anonim.txt /srv/samba/ozel/test_smbuser2.txt   # test artıkları
sudo chown -R root:smbgrup /srv/samba/public /srv/samba/ozel
sudo chmod 3775 /srv/samba/public          # setgid + sticky, diğerleri salt okur
sudo chmod 3770 /srv/samba/ozel            # setgid + sticky, diğerlerine erişim yok
sudo chmod 640  /srv/samba/ozel/proje_notu_SAHTE.txt
```

| Bit | Anlamı | Kapattığı bulgu |
|---|---|---|
| setgid (`2xxx`) | Yeni dosyalar klasörün grubunu (`smbgrup`) alır | B4 |
| sticky (`1xxx`) | Kullanıcı yalnızca kendi dosyasını silebilir | B3 (silme), B4 |
| `…770` | Grup dışına hiçbir erişim yok – Samba aşılsa bile Linux durdurur | B3, B4 |

Doğrulama:
```
drwxrwsr-t root smbgrup /srv/samba/public
drwxrws--T root smbgrup /srv/samba/ozel
-rw-r----- root smbgrup /srv/samba/ozel/proje_notu_SAHTE.txt
```

## 4.3 Samba katmanı

Yeni yapılandırma önce ayrı dosyaya yazılıp test edildi, sonra devreye alındı:
```
sudo nano /etc/samba/smb.conf.yeni
testparm -s /etc/samba/smb.conf.yeni            # Loaded services file OK.
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.zayif
sudo mv /etc/samba/smb.conf.yeni /etc/samba/smb.conf
sudo systemctl restart smbd
```
Tam yapılandırma: [`configs/smb.conf.guvenli`](../configs/smb.conf.guvenli)

| Ayar | Kapattığı bulgu |
|---|---|
| `guest ok = no` + `valid users = …` (her paylaşımda) | B1, B2, B3 |
| `write list = @smbgrup` (public, `read only = yes` ile) | B1 – herkes okur, yalnızca grup yazar |
| `force group = smbgrup`, `create mask = 0660/0664`, `directory mask = 0770/0775` | B4 |
| `map to guest = never` | B5 |
| `restrict anonymous = 2` | B6, B9 |
| `server signing = mandatory` | B7 |
| `server min protocol = SMB3` | B10 |
| `log level = 1 auth_audit:3` | B8 – kimlik doğrulama denemeleri |
| `vfs objects = full_audit` (+ `prefix = %u\|%I\|%S`) | B8 – dosya işlemleri (kullanıcı \| IP \| paylaşım) |
| `smb ports = 445` | B10 – 139/tcp kapandı |
| `load printers = no`, `disable spoolss = yes`, yazıcı paylaşımları kaldırıldı | B10 |
| `usershare allow guests = no`, `ntlm auth = ntlmv2-only` | B10 |
| `hosts allow = 192.168.111.0/24 127.0.0.1`, `hosts deny = ALL` | Ek: ağ kısıtlaması |
| `server string = Dosya Sunucusu`, genel paylaşım açıklamaları | B9, B11 |

Dinlenen portlar (`sudo ss -tlnp | grep smbd`): yalnızca `0.0.0.0:445` ve `[::]:445`.

## 4.4 Yeniden test – önce / sonra

Aynı komutlar düzeltme sonrası tekrar çalıştırıldı ([`evidence/sonra/`](../evidence/sonra/)).

| # | Test | ÖNCE | SONRA | Bulgu |
|---|---|---|---|---|
| 1 | Açık SMB portları | 139 + 445 | yalnızca 445 ✅ | B10 |
| 2 | Anonim paylaşım listeleme | 5 paylaşım görünüyor | `tree connect failed: NT_STATUS_ACCESS_DENIED` ✅ | B9 |
| 3 | smbmap NULL session | public R/W, arsiv R | `Access denied` ✅ | B1, B2 |
| 4 | Var olmayan kullanıcı | misafir olarak girdi | `NT_STATUS_LOGON_FAILURE` ✅ | B5 |
| 5 | Anonim kullanıcı listeleme | smbuser1, smbuser2 | `NT_STATUS_ACCESS_DENIED` ✅ | B6 |
| 6 | SMB sürümleri | 2.0.2 – 3.1.1 | yalnızca 3.1.1 ✅ | B10 |
| 7 | SMB imzalama | enabled but not required | enabled and **required** ✅ | B7 |
| 8 | Anonim → public yaz | başarılı | `tree connect failed` ✅ | B1 |
| 9 | Anonim → arsiv oku | sahte müşteri listesi indirildi | `tree connect failed` ✅ | B2 |
| 10 | smbuser2 → ozel | oku + yaz + başkasını sil | `tree connect failed` ✅ | B3 |
| 11 | smbuser2 → public | – | oku ✅ / yaz `ACCESS_DENIED` ✅ | politika |
| 12 | smbuser1 → ozel (meşru) | oku + yaz | oku + yaz ✅ | iş akışı korundu |
| 13 | smbuser1 → public yaz (meşru) | – | başarılı ✅ | iş akışı korundu |
| 14 | Kimlik doğrulama logu | kayıt yok | her deneme kullanıcı + IP + sonuçla ✅ | B8 |
| 15 | Dosya işlemi denetimi | yok | kullanıcı \| IP \| paylaşım \| işlem \| dosya ✅ | B8 |

Kanıt eşleşmesi: 03c→08a, 05a→08b, 05b→08c, 05f→08d, 05e→08e, 05d→08f, 06a→08g, 06b→08h, 06d/06g→08i,
–→08j, 06e→08k, –→08l, 06h→08m, –→08n.

### İzin matrisi – düzeltme sonrası

| Kimlik | public | arsiv | ozel |
|---|---|---|---|
| Anonim | ❌ | ❌ | ❌ |
| smbuser1 (smbgrup) | oku + yaz ✅ | oku *(politika)* | oku + yaz ✅ |
| smbuser2 | oku ✅ / yaz ❌ | oku *(politika)* | ❌ |

Test edilen tüm hücreler hedef politika ile birebir uyumludur. `arsiv` için kimliği doğrulanmış okuma bu turda
ayrıca test edilmemiştir; davranış `valid users` + `read only = yes` yapılandırmasından gelir.

### Log örnekleri

Kimlik doğrulama (08m) – var olmayan kullanıcı denemesi artık kayıtlı:
```
Auth: [SMB2,(null)] user [WORKGROUP]\[boyleBirKullaniciYok] ... with [NTLMv2]
      status [NT_STATUS_NO_SUCH_USER] workstation [KALI] remote host [ipv4:192.168.111.132:40776]
```
Dosya işlemleri (08n):
```
smbd_audit: smbuser1|192.168.111.132|ozel|connect|ok|ozel
smbd_audit: smbuser1|192.168.111.132|ozel|openat|ok|w|/srv/samba/ozel/test_smbu…
```

## 4.5 Artık riskler ve sınırlamalar

| Konu | Açıklama | Seviye |
|---|---|---|
| Anonim oturum | `Anonymous login successful`: oturum `nobody` olarak açılıyor ancak IPC$ dahil tüm paylaşımlar reddediliyor; bilgi sızmıyor | Bilgi |
| Sürüm tespiti | Nmap protokol davranışından `Samba smbd 4` tespit ediyor; yapılandırmayla gizlenemez | Bilgi |
| Zayıf kripto uyarısı | `Weak crypto is allowed by GnuTLS (NTLM)`: bağımsız sunucuda NTLM zorunlu → **kabul edilen artık risk** | Düşük |
| full_audit kapsamı | Paylaşım seviyesinde reddedilen işlemler (smbuser2 → ozel bağlantısı, smbuser2 → public yazma) VFS katmanına ulaşmadığından `smbd_audit`'te görünmüyor. Merkezi log toplama (SIEM) önerilir | Düşük |
| Log notları | `openat\|fail (No such file …)` satırları istemcinin dosya varlık kontrolüdür, saldırı belirtisi değildir | – |

## 4.6 Ek öneriler (bu çalışmada uygulanmadı)

- Sunucu güvenlik duvarı (`ufw`) ile 445/tcp'yi yalnızca yetkili ağa açmak (`hosts allow`'a ek katman).
- `server smb encrypt = required` ile SMB3 trafiğinin şifrelenmesi.
- Güçlü şifre politikası ve başarısız giriş eşiği; logların merkezi sisteme gönderilmesi.
- Paylaşım izinlerinin periyodik olarak bu çalışmadaki komutlarla yeniden denetlenmesi.

## 4.7 Kapanış

Test sonrası sunucuda kalan `test_smbuser1.txt` dosyaları silindi:
```
sudo rm /srv/samba/public/test_smbuser1.txt /srv/samba/ozel/test_smbuser1.txt
```
