# Çalışma Günlüğü

Bu dosya projenin adım adım ham kaydıdır. Her adımda çalıştırılan komut,
amacı ve çıktısı burada tutulur. Rapor (docs/01..04) bu günlükten derlenecektir.

## Laboratuvar Bilgileri

| Makine | Rol | İşletim Sistemi | IP | Ağ Tipi |
|---|---|---|---|---|
| kali | Denetçi | Kali Linux | 192.168.111.132/24 (eth0) | VMware NAT |
| smb-server | Hedef (Samba) | Ubuntu Server 26.04.1 LTS, kernel 7.0.0-44 | 192.168.111.137/24 (ens33) | VMware NAT |

- Ubuntu yönetici kullanıcısı: `smbadmin` (Samba test kullanıcıları ayrıca oluşturulacak)
- İki makine aynı alt ağda: 192.168.111.0/24

---

## Adım 1 – Ubuntu Server kurulumu ve IP tespiti

**Komut:** `ip a` (her iki makinede)
**Amaç:** Ağ arayüzlerini ve IP adreslerini görmek.

**Kanıt:** `evidence/kurulum/01-ubuntu-ip-a.png`, `evidence/kurulum/01-kali-ip-a.png`

### Ubuntu (smb-server) – ilgili kısım
```
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ... state UP
    link/ether 00:0c:29:88:4d:25
    inet 192.168.111.137/24 metric 100 brd 192.168.111.255 scope global dynamic ens33
```

### Kali – ilgili kısım
```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ... state UP
    link/ether 00:0c:29:2c:89:73
    inet 192.168.111.132/24 brd 192.168.111.255 scope global dynamic noprefixroute eth0
```

**Sonuç:** Her iki makine de DHCP ile aynı /24 alt ağdan IP almış. Birbirlerine
doğrudan erişebilmeleri bekleniyor (Adım 2'de doğrulanacak).
Not: Ubuntu açılışta 53 güncelleme bekliyor; Adım 2'de güncellenecek.

---

## Adım 2 – Bağlantı testi, güncelleme ve başlangıç taraması

### 2a – SSH erişimi
Kali'den `ssh smbadmin@192.168.111.137` ile Ubuntu'ya bağlanıldı; sonraki tüm
sunucu komutları bu oturumdan çalıştırıldı.

### 2b – Sistem güncellemesi
**Komutlar:** `sudo apt update` → `sudo apt upgrade -y`
**Amaç:** Samba kurulmadan önce sistemi güncel hale getirmek (eski yazılım = bulgu).
**Sonuç:** 53 paket hatasız yükseltildi (systemd 259.9, open-vm-tools, snapd vb.).
needrestart: "Running kernel seems to be up-to-date"; bazı servis yeniden başlatmaları ertelendi.
**Kanıt:** `evidence/kurulum/02-apt-upgrade.png`, `evidence/kurulum/02-apt-upgrade-son.png`

### 2c – Başlangıç (baseline) port taraması – Samba kurulmadan önce
**Komut (Kali):** `nmap -p 139,445 192.168.111.137`
**Amaç:** SMB portlarının servis kurulmadan önceki durumunu kayda geçirmek.
**Kanıt:** `evidence/once/02-nmap-samba-oncesi.png`

```
Nmap scan report for 192.168.111.137
Host is up (0.00081s latency).

PORT    STATE  SERVICE
139/tcp closed netbios-ssn
445/tcp closed microsoft-ds
MAC Address: 00:0C:29:88:4D:25 (VMware)
```

**Sonuç:** Hedef ayakta ve Kali'den erişilebilir ("Host is up", ~0.8 ms gecikme).
SMB portları (139, 445) kapalı → Samba kurulmadan önce SMB saldırı yüzeyi yok.

---

## Adım 3 – Samba kurulumu ve kullanıcılar

### 3a – Kurulum ve servis durumu
**Komutlar:** `sudo apt install samba -y`, `smbd --version`, `systemctl status smbd`
**Kanıt:** `evidence/kurulum/03-samba-kurulum.png`, `evidence/kurulum/03-samba-surum-kullanicilar.png`

```
Version 4.23.6-Ubuntu-4.23.6+dfsg-1ubuntu2.4

● smbd.service - Samba SMB Daemon
     Loaded: loaded (/usr/lib/systemd/system/smbd.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-05 15:19:12 UTC
     Status: "smbd: ready to serve connections..."
```
Not: Journal'daki `update-apparmor-samba-profile ... /etc/apparmor.d/samba/smbd-shares: No such file`
satırları zararsızdır; henüz tanımlı paylaşım olmadığı için AppArmor paylaşım profili oluşmamıştır.

### 3b – Yedek, grup ve kullanıcılar
```
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.orijinal
sudo groupadd smbgrup
sudo useradd -M -s /usr/sbin/nologin -G smbgrup smbuser1
sudo useradd -M -s /usr/sbin/nologin smbuser2
sudo smbpasswd -a smbuser1      → Added user smbuser1.
sudo smbpasswd -a smbuser2      → Added user smbuser2.
```

| Kimlik | Rol | Grup |
|---|---|---|
| (misafir) | Anonim | – |
| smbuser1 | Yetkili (okuma-yazma) | smbgrup |
| smbuser2 | Kısıtlı (sadece okuma olmalı) | – |

Kullanıcılar shell'siz (`/usr/sbin/nologin`) ve ev dizinsiz → SSH ile giriş yapamaz,
yalnızca SMB erişimi (en az yetki ilkesi). Samba şifreleri raporda/repoda yer almaz.

```
$ sudo pdbedit -L
smbuser1:1001:
smbuser2:1002:
```

### 3c – Samba sonrası port taraması
**Komut (Kali):** `nmap -sV -p 139,445 192.168.111.137`
**Kanıt:** `evidence/once/03-nmap-samba-sonrasi.png`

```
PORT    STATE SERVICE     VERSION
139/tcp open  netbios-ssn?
445/tcp open  netbios-ssn Samba smbd 4
MAC Address: 00:0C:29:88:4D:25 (VMware)
```

**Sonuç:** Samba kurulumuyla 139 ve 445 portları `closed` → `open` oldu; SMB saldırı yüzeyi
oluştu. Nmap servisi "Samba smbd 4" olarak tanıdı (dışarıdan sürüm bilgisi sızıyor).

---

## Adım 4 – Bilerek zayıf paylaşımların oluşturulması

### 4a/4b/4c – Klasörler, izinler, zararsız örnek dosyalar
**Kanıt:** `evidence/kurulum/04-klasorler-izinler.png`

```
sudo mkdir -p /srv/samba/{public,arsiv,ozel}
sudo chmod 777 /srv/samba/public /svr/samba/ozel     ← yazım hatası: /svr (doğrusu /srv)
sudo chmod 755 /srv/samba/arsiv
echo "SMB izin testi - zararsiz ornek dosya"               | sudo tee /srv/samba/public/ornek.txt
echo "SAHTE VERI - Musteri: Test Kisi, Tel: 0000000000"   | sudo tee /srv/samba/arsiv/musteri_listesi_SAHTE.txt
echo "SAHTE VERI - smbgrup'a ozel proje notu"             | sudo tee /srv/samba/ozel/proje_notu_SAHTE.txt
```

`ls -la /srv/samba/*` sonucu (ilk hali):
```
/srv/samba/arsiv:   drwxr-xr-x root root   musteri_listesi_SAHTE.txt (-rw-r--r--)
/srv/samba/ozel:    drwxr-xr-x root root   proje_notu_SAHTE.txt     (-rw-r--r--)   ← 777 olması gerekirken 755 kaldı
/srv/samba/public:  drwxrwxrwx root root   ornek.txt                (-rw-r--r--)
```

**Gözlem:** Yazım hatası nedeniyle `ozel` klasörü 755'te kaldı. `ls -la` doğrulaması sayesinde
fark edildi ve düzeltildi. Ders: her izin değişikliğinden sonra doğrulama yapılmalı.

### 4d – Varsayılan misafir eşlemesi
```
$ grep -n "map to guest" /etc/samba/smb.conf
105:   map to guest = bad user
```
**Not:** Ubuntu varsayılanı; var olmayan kullanıcı adıyla gelen bağlantılar misafire düşürülüyor.

### 4e – Yapılandırmanın doğrulanması
**Komutlar:** `testparm -s`, `sudo systemctl restart smbd`, `systemctl status smbd`
**Çıktı:** `configs/smb.conf.zayif` (tam testparm çıktısı)

```
Loaded services file OK.
Weak crypto is allowed by GnuTLS (e.g. NTLM as a compatibility fallback)
Server role: ROLE_STANDALONE
```
Servis yeniden başlatıldı: `Active: active (running) since Sat 2026-12-05 15:34:12 UTC`,
AppArmor profili güncellendi (`update-apparmor-samba-profile ... status=0/SUCCESS`).

**testparm'dan ilk gözlemler (bulgu adayları):**
| Ayar | Gözlem |
|---|---|
| `map to guest = Bad User` | Var olmayan kullanıcı adları misafire düşüyor |
| `usershare allow guests = Yes` | Normal kullanıcılar misafire açık "usershare" oluşturabilir |
| `Weak crypto is allowed (NTLM fallback)` | Zayıf kimlik doğrulama yöntemlerine geriye uyumluluk açık |
| `[print$]`, `[printers]` | Kullanılmayan yazıcı paylaşımları = gereksiz saldırı yüzeyi |
| `disable netbios = Yes` | nmbd kapalı; ancak smbd 139/tcp'yi dinlemeye devam ediyor (Adım 3c) |
| `[public]` guest ok + read only = No | Anonim okuma-yazma |
| `[arsiv]` guest ok | Anonim okuma |
| `[ozel]` valid users yok | Kimliği doğrulanan herkes erişebilir |

### 4f – Düzeltme ve kullanıcı doğrulaması
```
$ ls -ld /srv/samba/ozel
drwxrwxrwx 2 root root 4096 Dec  5 15:29 /srv/samba/ozel        ← yazım hatası düzeltildi (777)
$ id smbuser1
uid=1001(smbuser1) gid=1002(smbuser1) groups=1002(smbuser1),1001(smbgrup)
$ id smbuser2
uid=1002(smbuser2) gid=1003(smbuser2) groups=1003(smbuser2)
```
smbuser1 `smbgrup` üyesi, smbuser2 değil (beklendiği gibi).

---

## Adım 5 – Keşif (Kali, kimlik bilgisi olmadan)

Çıktılar Kali'de `~/smb-denetim/once/` altına `tee` ile kaydedildi.

### 5a – Anonim paylaşım listesi
**Komut:** `smbclient -L //192.168.111.137 -N` → `evidence/once/05a-smbclient-liste.txt`
**Sonuç:** Şifresiz olarak tüm paylaşım adları ve açıklamaları görülebiliyor
(print$, public, arsiv, ozel, IPC$). Açıklama "Sadece smbgrup icin" saldırgana hedef gösteriyor.
SMB1 ile workgroup listeleme denemesi başarısız → sunucu SMB1 desteklemiyor (olumlu).

### 5b – Anonim (NULL session) izin haritası
**Komut:** `smbmap -H 192.168.111.137` → `evidence/once/05b-smbmap-anonim.txt`

| Paylaşım | Anonim izin |
|---|---|
| print$ | NO ACCESS |
| **public** | **READ, WRITE** |
| **arsiv** | **READ ONLY** |
| ozel | NO ACCESS |
| IPC$ | NO ACCESS |

**Sonuç:** Kimlik bilgisi olmadan `public` okunup yazılabiliyor, `arsiv` okunabiliyor.

### 5c – "Bad User" testi
**Komut:** `smbmap -H 192.168.111.137 -u boyleBirKullaniciYok -p rastgele123` → `evidence/once/05c-smbmap-badUser.txt`
**Sonuç:** smbmap `Access denied` gösterdi; ancak smbclient ile çapraz kontrolde (5f)
misafire düşürmenin ÇALIŞTIĞI görüldü → smbmap bu senaryoda **yanlış negatif** verdi.

### 5d – Protokol ve imzalama
**Komut:** `nmap -p 445 --script smb-protocols,smb2-security-mode` → `evidence/once/05d-nmap-smb-script.txt`
**Sonuç:**
- Desteklenen sürümler: 2.0.2, 2.1, 3.0, 3.0.2, 3.1.1 → **SMB1 kapalı (olumlu)**
- `Message signing enabled but not required` → **SMB imzalama zorunlu değil (bulgu: relay/MITM riski)**

### 5e – Anonim kullanıcı listeleme
enum4linux-ng kurulumu Kali deposunun `503 Service Unavailable` hatası nedeniyle başarısız oldu
(ayna sunucu kaynaklı). Aynı kontrol Samba'nın kendi aracı `rpcclient` ile yapıldı.

**Komut:** `rpcclient -U "" -N 192.168.111.137 -c "enumdomusers"` → `evidence/once/05e-rpcclient-kullanicilar.txt`
```
user:[smbuser1] rid:[0x3e8]
user:[smbuser2] rid:[0x3e9]
```
**Bulgu – Anonim kullanıcı listeleme:** NULL session ile sunucudaki tüm Samba kullanıcı adları
şifresiz elde edildi. Saldırgan bu listeyle doğrudan şifre deneme (password spraying) yapabilir.
(RID 0x3e8 = 1000, 0x3e9 = 1001; onaltılık gösterim.)

### 5f – Bad User çapraz kontrolü (smbclient)
**Komut:** `smbclient //192.168.111.137/public -U 'boyleBirKullaniciYok%rastgele123' -c 'ls'`
→ `evidence/once/05f-smbclient-badUser.txt`
```
  .                                   D        0  Sat Dec  5 10:40:53 2026
  ..                                  D        0  Sat Dec  5 10:40:53 2026
  ornek.txt                           N       38  Sat Dec  5 10:29:37 2026
```
**Bulgu – Bad User → misafir eşlemesi doğrulandı:** Sistemde olmayan bir kullanıcı adı + rastgele
şifre reddedilmedi; bağlantı misafire düşürüldü ve `public` içeriği listelendi.
**Araç notu:** smbmap aynı senaryoda "Access denied" demişti → tek araca güvenilmemeli, çapraz kontrol şart.
**Yan gözlem:** `public` klasörünün değişiklik zamanı 10:40:53 (smbmap taramasıyla aynı dakika).
smbmap yazma iznini sınamak için geçici bir klasör oluşturup siler; bu işlem klasör zaman damgasında iz bırakmış
olabilir – ancak sunucu loglarına yansımadı (bkz. 5g).

### 5g – Sunucu tarafı loglar (savunma görünürlüğü)
```
$ sudo ls /var/log/samba
cores  log.  log.192.168.111.132  log.kali  log.rpcd_classic  log.rpcd_epmapper  log.rpcd_fsrvp
log.rpcd_lsad  log.rpcd_mdssvc  log.rpcd_spoolss  log.rpcd_winreg  log.rpcd_witness  log.samba-dcerpcd  log.smbd
$ sudo tail -n 30 /var/log/samba/log.kali
(boş çıktı)
```
**Gözlem:** Kali için iki ayrı log dosyası oluşmuş (`log.kali` = NetBIOS adı, `log.192.168.111.132` = IP),
ancak `log.kali` boş. Varsayılan log seviyesi (0) yalnızca hataları yazıyor; anonim bağlantılar ve
başarısız oturum açma denemeleri kayda geçmiyor olabilir → doğrulanacak.

```
$ sudo tail -n 30 /var/log/samba/log.192.168.111.132
[2026/12/05 15:23:43.914495,  0] source3/smbd/smb2_process.c:115(read_packet_remainder)
  read_fd_with_timeout failed for client 192.168.111.132 read error = NT_STATUS_END_OF_FILE.
[2026/12/05 15:23:43.929943,  0] source3/smbd/smb2_process.c:916(smbd_smb2_server_connection_read_handler)
  smbd_smb2_server_connection_read_handler: Invalid message type 128
```
**Zaman korelasyonu:** 15:23:43 UTC = 10:23:43 Kali saati (UTC-5) → Adım 3c'deki `nmap -sV` taraması.
Nmap'in sürüm tespiti için gönderdiği hatalı/yarım paketler seviye-0 "hata" olarak loglanmış.

**Bulgu – Yetersiz kayıt:** Saat 10:41 civarındaki anonim paylaşım listeleme (smbclient -L),
NULL session ile public/arsiv erişimi (smbmap) ve var olmayan kullanıcıyla giriş denemesi
**hiçbir log dosyasında yer almıyor**. Varsayılan `log level = 0` ile yönetici anonim erişimi ve
başarısız oturum açma denemelerini fark edemez. (Düzeltme: auth_audit loglaması – Adım 7.)

---

## Adım 6 – İzin matrisi (zararsız dosyalarla doğrulama)

Kali'de her kimlik için zararsız test dosyası oluşturuldu:
`echo "ZARARSIZ TEST DOSYASI - kimlik: <kimlik> - $(date)" > test_<kimlik>.txt`

| Test | Komut özeti | Sonuç | Kanıt |
|---|---|---|---|
| Anonim → public yaz | `put test_anonim.txt` | ✅ BAŞARILI | 06a |
| Anonim → arsiv oku | `get musteri_listesi_SAHTE.txt` | ✅ BAŞARILI (sahte müşteri verisi sızdı) | 06b |
| Anonim → arsiv yaz | `put test_anonim.txt` | ❌ NT_STATUS_ACCESS_DENIED | 06b |
| Anonim → ozel bağlan | `ls` | ❌ tree connect failed: NT_STATUS_ACCESS_DENIED | 06c |
| **smbuser2 → ozel oku** | `get proje_notu_SAHTE.txt` | ✅ **BAŞARILI – yetkisiz** | 06d |
| **smbuser2 → ozel yaz** | `put test_smbuser2.txt` | ✅ **BAŞARILI – yetkisiz** | 06d |
| smbuser1 → ozel yaz | `put test_smbuser1.txt` | ✅ BAŞARILI (meşru) | 06e |
| smbuser1 → arsiv yaz | `put test_smbuser1.txt` | ❌ NT_STATUS_ACCESS_DENIED (doğru) | 06f |

### Özet izin matrisi (düzeltme ÖNCESİ)
| Kimlik | public oku | public yaz | arsiv oku | arsiv yaz | ozel oku | ozel yaz |
|---|---|---|---|---|---|---|
| Anonim | ✅ (05f) | ✅ 🔴 | ✅ 🔴 | ❌ | ❌ | ❌ |
| smbuser1 | – | – | – | ❌ | – | ✅ |
| smbuser2 | – | – | – | – | ✅ 🔴 | ✅ 🔴 |
`–` = bu aşamada test edilmedi.

### Sunucu tarafı (evidence/once/06-sunucu-ls-la.txt)
```
/srv/samba/public:
-rwxrw-rw-+ 1 nobody   nogroup   73 Dec  5 16:04 test_anonim.txt
/srv/samba/ozel:
drwxrwxrwx  2 root     root    4096 Dec  5 16:04 .
-rwxr--r--+ 1 smbuser1 smbuser1  75 Dec  5 16:04 test_smbuser1.txt
-rwxr--r--+ 1 smbuser2 smbuser2  75 Dec  5 16:04 test_smbuser2.txt
```
**Gözlemler:**
- Anonim dosyanın sahibi `nobody:nogroup` → Samba misafiri Linux'ta `nobody`'ye eşliyor (doğrulandı).
- `test_anonim.txt` izinleri `rw-rw-` (grup + diğerleri yazabilir) → misafirin bıraktığı dosyayı
  sunucudaki herkes değiştirebilir (`create mask = 0777` etkisi). Sahipteki `x` biti, Samba'nın DOS
  "Archive" (A) özniteliğini sahip-çalıştırma bitine eşlemesinden (`map archive`) kaynaklanıyor.
- Satır sonundaki `+` → dosyada POSIX ACL (genişletilmiş erişim listesi) var; `getfacl` ile incelenebilir.
- `ozel` klasörü 777 ve **sticky bit yok** → klasöre yazabilen herkes başkasının dosyasını silebilir/yeniden
  adlandırabilir (Adım 6g'de test edilecek).
- Zaman: sunucu 16:04 UTC = Kali 11:04 (UTC-5), smbclient çıktılarıyla tutarlı.

**Bulgu – Bozuk erişim kontrolü (ozel):** "Sadece smbgrup icin" olarak tanımlanan paylaşımda grup üyesi
olmayan smbuser2 dosya okuyup yazabildi. Neden: `valid users` tanımı yok + klasör izni 777.

### 6g – Grup dışı kullanıcının başkasının dosyasını silmesi
**Komut:** `smbclient //192.168.111.137/ozel -U smbuser2 -c 'rm test_smbuser1.txt; ls'`
→ `evidence/once/06g-smbuser2-silme.txt`
**Sonuç:** Hata mesajı yok; `ls` çıktısında `test_smbuser1.txt` artık bulunmuyor → **silme başarılı**.
(Yalnızca kendi test dosyamız silindi; SAHTE proje notuna dokunulmadı.)
**Bulgu – Yetkisiz silme:** Grup dışı smbuser2, yetkili smbuser1'in dosyasını sildi.
Neden: klasör 777 + sticky bit yok + `valid users` yok. Veri bütünlüğü/erişilebilirlik riski
(fidye yazılımı senaryosu).

### 6h – Log kontrolü
`sudo tail -n 20 /var/log/samba/log.192.168.111.132` → yalnızca 15:23'teki nmap kayıtları.
16:04–16:08 UTC arasındaki anonim yükleme, sahte müşteri listesinin indirilmesi, yetkisiz okuma/yazma
ve silme işlemlerinin **hiçbiri loglanmamış** → Yetersiz kayıt bulgusu güçlendi.
→ `evidence/once/06h-sunucu-log-kontrol.txt`

### Güncel izin matrisi (düzeltme ÖNCESİ)
| Kimlik | public oku | public yaz | arsiv oku | arsiv yaz | ozel oku | ozel yaz | ozel başkasını sil |
|---|---|---|---|---|---|---|---|
| Anonim | ✅ 🔴 | ✅ 🔴 | ✅ 🔴 | ❌ | ❌ | ❌ | – |
| smbuser1 | – | – | – | ❌ | – | ✅ | – |
| smbuser2 | – | – | – | – | ✅ 🔴 | ✅ 🔴 | ✅ 🔴 |

---

## Adım 7 – Düzeltme (Hardening)

### Hedef erişim politikası
| Kimlik | public | arsiv | ozel |
|---|---|---|---|
| Anonim | ❌ | ❌ | ❌ |
| smbuser1 (smbgrup) | oku + yaz | oku | oku + yaz |
| smbuser2 | oku | oku | ❌ |

### 7a – Test dosyalarının temizlenmesi
`sudo rm /srv/samba/public/test_anonim.txt /srv/samba/ozel/test_smbuser2.txt`

### 7b – Dosya sistemi katmanı
```
sudo chown -R root:smbgrup /srv/samba/public /srv/samba/ozel
sudo chmod 3775 /srv/samba/public
sudo chmod 3770 /srv/samba/ozelsudo chmod 640 ...   ← iki komut tek satırda birleşmiş, chmod hata verdi
sudo chmod 640 /srv/samba/ozel/proje_notu_SAHTE.txt
```
İlk `ls -la` sonucu:
```
/srv/samba/ozel:    drwxrwxrwx root smbgrup   ← 3770 UYGULANMADI (düzeltilecek)
  -rw-r----- root smbgrup proje_notu_SAHTE.txt
/srv/samba/public:  drwxrwsr-t root smbgrup   ← setgid + sticky ✓
  -rw-r--r-- root smbgrup ornek.txt
```

### 7c/7d – Yeni smb.conf
`/etc/samba/smb.conf.yeni` yazıldı → `testparm -s /etc/samba/smb.conf.yeni` → `Loaded services file OK.`
→ `configs/smb.conf.guvenli`
Gözlemler:
- `smb ports = 445` → testparm'da `server smb transports = 445` (Samba 4.23'teki yeni ad)
- `server signing = mandatory` → `required` olarak gösteriliyor (eş anlamlı)
- `log level = 1 auth_audit:3` testparm çıktısında görünmüyor; ancak dosyada mevcut
  (`grep -n "log" /etc/samba/smb.conf` → satır 32). Etkisi Adım 8'de log içeriğiyle doğrulanacak.
- "Weak crypto is allowed by GnuTLS" uyarısı sürüyor: smb.conf ayarı değil, GnuTLS kütüphanesinin
  NTLM'in ihtiyaç duyduğu eski algoritmalara (MD4/RC4) izin verdiğini bildiriyor. Bağımsız (standalone)
  sunucuda NTLM'den tamamen vazgeçilemediği için **kabul edilen artık risk** olarak raporlanacak.

Uygulama:
```
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.zayif
sudo mv /etc/samba/smb.conf.yeni /etc/samba/smb.conf
sudo systemctl restart smbd   → active (running) since 16:13:45 UTC
```
Dinlenen portlar:
```
$ sudo ss -tlnp | grep smbd
LISTEN 0 50  0.0.0.0:445  0.0.0.0:*  users:(("smbd",pid=19202,fd=28))
LISTEN 0 50     [::]:445     [::]:*  users:(("smbd",pid=19202,fd=27))
```
→ 139/tcp kapandı, yalnızca 445 dinleniyor ✓

### 7e – Eksik izin düzeltmesi
```
$ sudo chmod 3770 /srv/samba/ozel
$ ls -ld /srv/samba/ozel
drwxrws--T 2 root smbgrup 4096 Dec  5 16:10 /srv/samba/ozel
```
→ setgid (`s`) + sticky (`T`), diğerlerine erişim yok ✓
(İkinci yazım hatası örneği: değişiklik sonrası doğrulama yapılmasaydı `ozel` 777 kalacaktı.)

---

## Adım 8 – Yeniden test (düzeltme SONRASI)

Aynı komutlar Kali'de `~/smb-denetim/sonra/` altında tekrarlandı → `evidence/sonra/08a…08n`

### Önce / sonra karşılaştırması
| # | Test | ÖNCE | SONRA | Kanıt (önce → sonra) |
|---|---|---|---|---|
| 1 | Açık SMB portları | 139 + 445 | yalnızca 445 ✅ | 03c → 08a |
| 2 | Anonim paylaşım listeleme | 5 paylaşım görünüyor | `tree connect failed: NT_STATUS_ACCESS_DENIED` ✅ | 05a → 08b |
| 3 | smbmap NULL session | public R/W, arsiv R | `Access denied` ✅ | 05b → 08c |
| 4 | Bad User → misafir | public listelendi | `NT_STATUS_LOGON_FAILURE` ✅ | 05f → 08d |
| 5 | Anonim kullanıcı listeleme | smbuser1, smbuser2 sızdı | `NT_STATUS_ACCESS_DENIED` ✅ | 05e → 08e |
| 6 | SMB sürümleri | 2.0.2 – 3.1.1 | yalnızca 3.1.1 ✅ | 05d → 08f |
| 7 | SMB imzalama | enabled but not required | enabled and **required** ✅ | 05d → 08f |
| 8 | Anonim → public yaz | BAŞARILI | `tree connect failed` ✅ | 06a → 08g |
| 9 | Anonim → arsiv oku | sahte müşteri listesi indirildi | `tree connect failed` ✅ | 06b → 08h |
| 10 | smbuser2 → ozel | oku + yaz + başkasını sil | `tree connect failed` ✅ | 06d/06g → 08i |
| 11 | smbuser2 → public | (test edilmedi) | oku ✅ / yaz ❌ (write list çalışıyor) | – → 08j |
| 12 | smbuser1 → ozel (meşru) | oku + yaz | oku + yaz ✅ (iş akışı bozulmadı) | 06e → 08k |
| 13 | smbuser1 → public yaz (meşru) | (test edilmedi) | BAŞARILI ✅ | – → 08l |
| 14 | Kimlik doğrulama logu | hiç kayıt yok | her deneme IP + kullanıcı + sonuçla loglanıyor ✅ | 06h → 08m |
| 15 | Dosya işlemi denetimi | yok | kullanıcı \| IP \| paylaşım \| işlem \| dosya ✅ | – → 08n |

### İzin matrisi – SONRA (hedef politika ile birebir uyumlu)
| Kimlik | public | arsiv | ozel |
|---|---|---|---|
| Anonim | ❌ | ❌ | ❌ |
| smbuser1 (smbgrup) | oku + yaz | (oku – politika) | oku + yaz |
| smbuser2 | oku (yaz ❌) | (oku – politika) | ❌ |

### Log analizi (08m – auth_audit)
Saat eşleştirmesi (sunucu UTC = Kali + 5 saat):
- 16:18:47 → `boyleBirKullaniciYok` … `status [NT_STATUS_NO_SUCH_USER]` … `remote host [ipv4:192.168.111.132]` → Bad User denemesi artık **kayıtlı**
- 16:19:19 / 16:19:23 → smbclient `-N`, önce Kali'deki yerel kullanıcı adını (`kali`) şifresiz denedi
  (NO_SUCH_USER), sonra anonime geçti → `became [nobody]` → paylaşım erişimi reddedildi (08g/08h)
- 16:19:32 – 16:19:53 → smbuser2 ve smbuser1 NTLMv2 ile başarılı oturum açtı (SID sonekleri: smbuser1 = 1000,
  smbuser2 = 1001, nobody = 501 / misafir)
- `log level = 1 auth_audit:3` ayarının etkin olduğu davranışla doğrulandı.

### Artık riskler / sınırlamalar
- **Anonim oturum (session) kurulabiliyor:** `Anonymous login successful` → oturum `nobody` olarak açılıyor,
  ancak IPC$ ve tüm paylaşımlar reddediliyor (`restrict anonymous = 2`). Bilgi sızmıyor; bilgi notu.
- **Sürüm bilgisi:** Nmap hâlâ `Samba smbd 4` tespit ediyor (protokol davranışından); yapılandırmayla gizlenemez. Düşük.
- **Zayıf kripto (GnuTLS/NTLM):** Bağımsız sunucuda NTLM zorunlu; kabul edilen artık risk.
- **full_audit sınırı:** Paylaşım seviyesinde reddedilen işlemler (smbuser2 → ozel tree connect, smbuser2 → public
  yazma) VFS katmanına ulaşmadığı için `smbd_audit`'te görünmüyor; başarılı oturum açma auth logunda var.
  Reddedilen paylaşım bağlantılarını görmek için daha yüksek log seviyesi ya da merkezi log/SIEM gerekir.
- `openat|fail (No such file …)` satırları istemcinin dosya var mı kontrolüdür, saldırı belirtisi değildir.
