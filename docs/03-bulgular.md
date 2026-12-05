# 3. Bulgular

Düzeltme **öncesi** durum. Her bulgunun düzeltmesi ve yeniden test sonucu [04-iyilestirme.md](04-iyilestirme.md)
dosyasındadır.

## 3.1 Özet

| ID | Bulgu | Risk | Kanıt |
|---|---|---|---|
| B1 | `public` paylaşımına anonim okuma + yazma | 🔴 Kritik | 05b, 06a |
| B2 | `arsiv` paylaşımından anonim veri okuma | 🟠 Yüksek | 05b, 06b |
| B3 | `ozel` paylaşımında bozuk erişim kontrolü (okuma, yazma, başkasının dosyasını silme) | 🟠 Yüksek | 06d, 06g |
| B4 | Gevşek dosya sistemi izinleri (777, `create mask 0777`, sticky bit yok) | 🟡 Orta | 06-sunucu-ls-la |
| B5 | Var olmayan kullanıcının misafire düşürülmesi (`map to guest = Bad User`) | 🟡 Orta | 05f |
| B6 | NULL session ile kullanıcı listeleme | 🟡 Orta | 05e |
| B7 | SMB imzalama zorunlu değil | 🟡 Orta | 05d |
| B8 | Yetersiz kayıt: anonim erişim, başarısız giriş ve dosya işlemleri loglanmıyor | 🟡 Orta | 06h |
| B9 | NULL session ile paylaşım listeleme | 🔵 Düşük | 05a |
| B10 | Gereksiz saldırı yüzeyi (139/tcp, yazıcı paylaşımları, `usershare allow guests`, SMB 2.x) | 🔵 Düşük | 03c, 05d, configs |
| B11 | Servis/sürüm bilgisi dışarıdan görülebiliyor | ⚪ Bilgi | 03c |

**Olumlu gözlemler**
- SMB1 (NT1) sunucu tarafından desteklenmiyor (05a, 05d).
- `read only` kuralı hem anonim kullanıcıyı hem yetkili kullanıcıyı durdurdu (06b, 06f).
- Anonim kullanıcı `valid users`/`guest ok` kısıtı olan `ozel` paylaşımına bağlanamadı (06c).

---

## B1 – `public` paylaşımına anonim okuma + yazma — 🔴 Kritik

**Neden:** `guest ok = yes` + `read only = no` + klasör izni `777` + `create mask = 0777`.

**Kanıt:**
```
$ smbmap -H 192.168.111.137                       (05b)
[+] IP: 192.168.111.137:445   Status: NULL Session
        public          READ, WRITE     Herkese acik paylasim

$ smbclient //192.168.111.137/public -N -c 'put test_anonim.txt; ls'      (06a)
putting file test_anonim.txt as \test_anonim.txt
  test_anonim.txt                     A       73  Sat Dec  5 11:04:24 2026
```
Sunucu tarafında dosyanın sahibi `nobody:nogroup` ve izni `-rwxrw-rw-` → misafirin bıraktığı dosyayı sunucudaki
herkes değiştirebilir.

**Etki:** Kimlik bilgisi olmayan herkes paylaşıma dosya bırakabilir (zararlı yazılım dağıtımı, sahte belge,
disk doldurma) ve mevcut dosyaları okuyabilir.

## B2 – `arsiv` paylaşımından anonim veri okuma — 🟠 Yüksek

**Neden:** `guest ok = yes` (salt okunur).

**Kanıt:**
```
$ smbclient //192.168.111.137/arsiv -N -c 'get musteri_listesi_SAHTE.txt; put test_anonim.txt'   (06b)
getting file \musteri_listesi_SAHTE.txt of size 49 as musteri_listesi_SAHTE.txt
NT_STATUS_ACCESS_DENIED opening remote file \test_anonim.txt
```
**Etki:** Şifresiz bir kişi "müşteri listesini" indirdi. Gerçek veride bu bir kişisel veri ihlali (KVKK) olurdu.
Yazma engellendi (olumlu).

## B3 – `ozel` paylaşımında bozuk erişim kontrolü — 🟠 Yüksek

**Neden:** Paylaşım "Sadece smbgrup icin" olarak tanımlanmış ancak `valid users` yazılmamış; klasör `777`, sticky bit yok.

**Kanıt:** `smbuser2`, `smbgrup` üyesi değil (`id smbuser2` → `groups=1003(smbuser2)`).
```
$ smbclient //192.168.111.137/ozel -U smbuser2 -c 'get proje_notu_SAHTE.txt; put test_smbuser2.txt; ls'  (06d)
getting file \proje_notu_SAHTE.txt of size 39 ...
putting file test_smbuser2.txt as \test_smbuser2.txt ...

$ smbclient //192.168.111.137/ozel -U smbuser2 -c 'rm test_smbuser1.txt; ls'     (06g)
  test_smbuser2.txt                   A       75  ...
  proje_notu_SAHTE.txt                N       39  ...          ← test_smbuser1.txt silinmiş
```
**Etki:** Grup dışı bir kullanıcı gizli olması gereken veriyi okudu, paylaşıma yazdı ve **yetkili kullanıcının
dosyasını sildi** (gizlilik + bütünlük + erişilebilirlik). Fidye yazılımı senaryosunda aynı yetki kullanılır.

## B4 – Gevşek dosya sistemi izinleri — 🟡 Orta

**Neden / kanıt** (06-sunucu-ls-la):
```
drwxrwxrwx  root root      /srv/samba/ozel          ← herkes yazabilir, sticky bit yok
-rwxrw-rw-+ nobody nogroup public/test_anonim.txt   ← create mask 0777 etkisi
```
**Etki:** Samba katmanındaki hatalar dosya sistemi katmanında yakalanmıyor (derinlemesine savunma yok). B3'teki
silme işlemini mümkün kılan, klasördeki yazma izninin sticky bit olmadan verilmesidir.

**Not:** Laboratuvar kurulumunda iki kez yazım hatası (`/svr/...`, birleşik komut) nedeniyle `chmod` uygulanmadı;
her ikisi de `ls -la` doğrulamasıyla yakalandı → izin değişikliklerinden sonra doğrulama yapılmalıdır.

## B5 – Var olmayan kullanıcının misafire düşürülmesi — 🟡 Orta

**Neden:** Ubuntu varsayılanı `map to guest = bad user` (`grep -n` → satır 105).

**Kanıt:**
```
$ smbclient //192.168.111.137/public -U 'boyleBirKullaniciYok%rastgele123' -c 'ls'   (05f)
  .                                   D        0  Sat Dec  5 10:40:53 2026
  ornek.txt                           N       38  Sat Dec  5 10:29:37 2026
```
**Etki:** Yanlış kullanıcı adı reddedilmek yerine misafir haklarıyla kabul ediliyor; B1/B2'yi "rastgele bir kullanıcı
adı yazan herkese" genişletir ve kullanıcının hatalı giriş yaptığını fark etmesini engeller.
**Not:** smbmap aynı testte "Access denied" verdi (yanlış negatif, 05c).

## B6 – NULL session ile kullanıcı listeleme — 🟡 Orta

**Kanıt:**
```
$ rpcclient -U "" -N 192.168.111.137 -c "enumdomusers"     (05e)
user:[smbuser1] rid:[0x3e8]
user:[smbuser2] rid:[0x3e9]
```
**Etki:** Saldırgan şifresiz olarak geçerli kullanıcı adlarının tam listesini elde eder; bir sonraki adım bu
hesaplara şifre denemesi (password spraying) olur.

## B7 – SMB imzalama zorunlu değil — 🟡 Orta

**Kanıt:**
```
$ nmap -p 445 --script smb-protocols,smb2-security-mode 192.168.111.137     (05d)
|     2.0.2 / 2.1 / 3.0 / 3.0.2 / 3.1.1
|   3.1.1:
|_    Message signing enabled but not required
```
**Etki:** Ağ üzerindeki bir saldırgan SMB trafiğine araya girme (MITM) ve NTLM relay saldırıları yapabilir.

## B8 – Yetersiz kayıt (logging) — 🟡 Orta

**Neden:** `log level` tanımlı değil (varsayılan 0 → yalnızca hatalar); dosya işlemi denetimi yok.

**Kanıt:** Kali için tutulan log dosyasında (`/var/log/samba/log.192.168.111.132`) yalnızca 15:23 UTC'deki
`nmap -sV` taramasının bozuk paket hataları var. 16:04–16:08 UTC arasında yapılan anonim yükleme, sahte müşteri
listesinin indirilmesi, yetkisiz okuma/yazma ve silme işlemlerinin **hiçbiri** kayıtlı değil (06h).

**Etki:** Yukarıdaki saldırıların hiçbiri sonradan tespit edilemez; olay müdahalesi ve adli inceleme mümkün değildir.

## B9 – NULL session ile paylaşım listeleme — 🔵 Düşük

**Kanıt:** `smbclient -L //192.168.111.137 -N` → `print$`, `public`, `arsiv`, `ozel`, `IPC$` ve açıklamaları (05a).
**Etki:** Saldırgana hedef listesi verir; "Sadece smbgrup icin" gibi açıklamalar en değerli paylaşımı işaret eder.

## B10 – Gereksiz saldırı yüzeyi — 🔵 Düşük

- 139/tcp açık (`disable netbios = yes` olmasına rağmen smbd dinliyor) – 03c
- Kullanılmayan `[printers]` ve `[print$]` paylaşımları – configs/smb.conf.zayif
- `usershare allow guests = Yes` – sunucudaki kullanıcılar misafire açık paylaşım oluşturabilir
- SMB 2.0.2 / 2.1 sürümleri kabul ediliyor – 05d

## B11 – Sürüm bilgisi — ⚪ Bilgi

`nmap -sV` → `445/tcp open netbios-ssn Samba smbd 4`; IPC$ açıklaması `smb-server server (Samba, Ubuntu)` (03c, 05a).
Saldırganın bilinen zafiyet (CVE) araştırmasını kolaylaştırır.

---

## 3.2 İzin matrisi (düzeltme öncesi)

| Kimlik | public oku | public yaz | arsiv oku | arsiv yaz | ozel oku | ozel yaz | ozel başkasını sil |
|---|---|---|---|---|---|---|---|
| Anonim | ✅ 🔴 | ✅ 🔴 | ✅ 🔴 | ❌ | ❌ | ❌ | – |
| smbuser1 | – | – | – | ❌ | – | ✅ | – |
| smbuser2 | – | – | – | – | ✅ 🔴 | ✅ 🔴 | ✅ 🔴 |

🔴 = olmaması gereken erişim · `–` = bu aşamada test edilmedi
