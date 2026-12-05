# 1. Laboratuvar Kurulumu

## 1.1 Topoloji

```
┌──────────────────────────┐                         ┌──────────────────────────┐
│  kali                    │      VMware NAT ağı     │  smb-server              │
│  Denetçi / saldırgan     │ ──────────────────────▶ │  Hedef (Samba)           │
│  Kali Linux              │    192.168.111.0/24     │  Ubuntu Server 26.04.1   │
│  192.168.111.132 (eth0)  │     SMB: TCP 445/139    │  192.168.111.137 (ens33) │
└──────────────────────────┘                         └──────────────────────────┘
```

| Makine | Rol | İşletim sistemi | IP | Ağ |
|---|---|---|---|---|
| kali | Denetçi | Kali Linux | 192.168.111.132/24 | VMware NAT |
| smb-server | Hedef | Ubuntu Server 26.04.1 LTS (kernel 7.0.0-44) | 192.168.111.137/24 | VMware NAT |

Kanıt: [`evidence/kurulum/01-ubuntu-ip-a.png`](../evidence/kurulum/01-ubuntu-ip-a.png),
[`evidence/kurulum/01-kali-ip-a.png`](../evidence/kurulum/01-kali-ip-a.png)

Tüm çalışma, kişisel bilgisayardaki izole sanal laboratuvarda, **sahibi olunan sistemler** üzerinde yapılmıştır.

## 1.2 Sunucu hazırlığı

| İşlem | Komut | Amaç |
|---|---|---|
| Kurulum | Ubuntu Server + OpenSSH | Sunucunun Kali'den SSH ile yönetilmesi |
| Güncelleme | `sudo apt update && sudo apt upgrade -y` | 53 paket yükseltildi; Samba güncel bir sistem üzerine kuruldu |
| Samba | `sudo apt install samba -y` | Samba **4.23.6** (`smbd --version`) |
| Yedek | `sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.orijinal` | Geri dönülebilir başlangıç noktası |

Kanıt: [`evidence/kurulum/02-apt-upgrade.png`](../evidence/kurulum/02-apt-upgrade.png),
[`evidence/kurulum/03-samba-kurulum.png`](../evidence/kurulum/03-samba-kurulum.png),
[`evidence/kurulum/03-samba-surum-kullanicilar.png`](../evidence/kurulum/03-samba-surum-kullanicilar.png)

## 1.3 Test kimlikleri

| Kimlik | Rol | Linux grubu | Not |
|---|---|---|---|
| *(anonim / misafir)* | Ağdaki herhangi biri | – | Samba'da Linux `nobody` kullanıcısına eşlenir |
| `smbuser1` | Yetkili kullanıcı | `smbgrup` | uid 1001 |
| `smbuser2` | Kısıtlı kullanıcı | – | uid 1002 |

```
sudo groupadd smbgrup
sudo useradd -M -s /usr/sbin/nologin -G smbgrup smbuser1
sudo useradd -M -s /usr/sbin/nologin smbuser2
sudo smbpasswd -a smbuser1
sudo smbpasswd -a smbuser2
```

Kullanıcılar ev dizinsiz ve kabuksuz (`/usr/sbin/nologin`) oluşturuldu: SSH ile giriş yapamazlar, yalnızca SMB
erişimleri vardır (en az yetki ilkesi). Samba şifreleri ayrı bir veritabanında tutulur (`pdbedit -L`) ve
bu repoda **yer almaz**.

## 1.4 Paylaşımlar ve zararsız örnek dosyalar

| Paylaşım | Yol | Örnek dosya | Kasıtlı zafiyet |
|---|---|---|---|
| `public` | `/srv/samba/public` | `ornek.txt` | Anonim okuma + yazma |
| `arsiv` | `/srv/samba/arsiv` | `musteri_listesi_SAHTE.txt` | Anonim okuma |
| `ozel` | `/srv/samba/ozel` | `proje_notu_SAHTE.txt` | `valid users` yok → kimliği doğrulanan herkes erişir |

Tüm örnek dosyalar tek satırlık, **SAHTE** etiketli test içeriğidir; gerçek kişisel veri kullanılmamıştır.

Zayıf yapılandırma: [`configs/smb.conf.zayif`](../configs/smb.conf.zayif)
