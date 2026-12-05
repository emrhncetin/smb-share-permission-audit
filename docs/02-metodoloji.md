# 2. Metodoloji

## 2.1 Kapsam ve kurallar

- **Kapsam:** Yalnızca `smb-server` (192.168.111.137) üzerindeki Samba servisi.
- **Yetki:** Hedef sistem bu çalışma için kurulmuş, sahibi olunan bir test sunucusudur.
- **Zararsızlık:** Yazma testlerinde yalnızca `ZARARSIZ TEST DOSYASI - kimlik: … - <tarih>` içerikli dosyalar
  kullanıldı; silme testi yalnızca kendi test dosyamız üzerinde yapıldı; SAHTE örnek dosyalar değiştirilmedi.
- **Kapsam dışı:** Şifre kırma / şifre deneme (brute force, password spraying), istismar (exploit), DoS.
  Kullanıcı adlarının sızması riski belgelendi ancak bu adlara şifre denenmedi.
- **Temizlik:** Test sonrası sunucuda bırakılan tüm test dosyaları silindi.

## 2.2 Aşamalar

| Aşama | İçerik | Kanıt klasörü |
|---|---|---|
| 0. Başlangıç | Samba kurulmadan önce port durumu | `evidence/once/02-*` |
| 1. Keşif | Port/sürüm, anonim paylaşım ve kullanıcı listeleme, protokol/imzalama | `evidence/once/03-*`, `05*` |
| 2. Doğrulama | Üç kimlikle (anonim, smbuser1, smbuser2) zararsız dosyalarla okuma/yazma/silme | `evidence/once/06*` |
| 3. Düzeltme | Samba ve dosya sistemi katmanında sıkılaştırma | `configs/smb.conf.guvenli` |
| 4. Yeniden test | Aynı komutların düzeltme sonrası tekrarı + log doğrulaması | `evidence/sonra/08*` |

Önce/sonra karşılaştırmasının geçerli olması için iki aşamada **birebir aynı komutlar** kullanıldı; değişen tek
şey sunucu yapılandırmasıdır.

## 2.3 Araçlar

| Araç | Kullanım amacı |
|---|---|
| `nmap` | Port durumu (`-p 139,445`), servis/sürüm (`-sV`), NSE: `smb-protocols`, `smb2-security-mode` |
| `smbclient` | Anonim paylaşım listeleme (`-L -N`), paylaşıma bağlanıp `get` / `put` / `rm` / `ls` |
| `smbmap` | Paylaşım bazında izin haritası (NO ACCESS / READ ONLY / READ, WRITE) |
| `rpcclient` | NULL session ile kullanıcı listeleme (`enumdomusers`) |
| `testparm` | smb.conf sözdizimi ve etkin ayarlar |
| `ls -la`, `id`, `ss -tlnp` | Sunucu tarafında dosya sahipliği/izinleri, grup üyelikleri, dinlenen portlar |
| `tail`, `journalctl` | Samba kimlik doğrulama logu ve `full_audit` dosya işlem kayıtları |

`enum4linux-ng` kurulumu Kali deposunun geçici `503 Service Unavailable` hatası nedeniyle yapılamadı;
aynı kontrol (NULL session ile kullanıcı listeleme) doğrudan `rpcclient` ile yapıldı.

## 2.4 Çapraz doğrulama ilkesi

Her bulgu mümkün olduğunda **iki farklı araçla** doğrulandı. Bu ilkenin gerekliliği çalışma sırasında görüldü:

> `map to guest = Bad User` testinde **smbmap** "Access denied" sonucunu verdi (yanlış negatif).
> Aynı test **smbclient** ile tekrarlandığında var olmayan kullanıcı adının misafire düşürüldüğü ve paylaşım
> içeriğinin listelendiği görüldü ([05c](../evidence/once/05c-smbmap-badUser.txt) ↔
> [05f](../evidence/once/05f-smbclient-badUser.txt)). Yalnızca smbmap'e güvenilseydi bulgu kaçırılacaktı.

Ayrıca istemci tarafındaki her sonuç sunucu tarafında (`ls -la`, loglar) kontrol edildi.

## 2.5 Kanıt toplama

- Kali'de her komut `KOMUT 2>&1 | tee DOSYA.txt` biçiminde çalıştırıldı: `2>&1` hata çıkışını da yakalar
  (ör. `NT_STATUS_ACCESS_DENIED` mesajları), `tee` çıktıyı hem ekrana hem dosyaya yazar.
- Dosya adları adım numarasıyla başlar (`05a-…`, `08k-…`); önce/sonra karşılığı aynı sıradadır.
- smbmap çıktılarındaki banner ve ilerleme animasyonu satırları okunabilirlik için çıkarılmıştır; sonuç satırları
  değiştirilmemiştir.
- Zaman damgaları: sunucu logları **UTC**, Kali çıktıları **UTC−5** gösterir (ör. 16:19 UTC = 11:19 Kali).

## 2.6 Risk derecelendirmesi

| Seviye | Ölçüt |
|---|---|
| Kritik | Kimlik bilgisi olmadan veriye yazma / sistemi kötüye kullanma |
| Yüksek | Yetkisiz kişinin hassas veriyi okuması, değiştirmesi veya silmesi |
| Orta | Doğrudan erişim sağlamayan ama saldırıyı kolaylaştıran ya da tespiti engelleyen zayıflık |
| Düşük | Saldırı yüzeyini gereksiz büyüten, tek başına etkisi sınırlı durum |
| Bilgi | Doğrudan risk oluşturmayan gözlem |

Derecelendirme nitel bir değerlendirmedir; resmi CVSS puanlaması yapılmamıştır.
