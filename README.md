# SMB Paylaşım İzinlerinin Denetimi

> Sızma testi dersi ödevi · Aralık 2026

**Amaç:** SMB paylaşımlarındaki anonim okuma ve yazma risklerini belirlemek.
**Yöntem:** Kendi test sunucusunda misafir ve yetkili kullanıcı izinlerini zararsız örnek dosyalarla doğrulamak,
ardından izinleri düzenleyip aynı testlerle düzeltmeyi kanıtlamak.

> ⚠️ Bu çalışma, izole bir sanal laboratuvarda **sahibi olunan sistemler** üzerinde yapılmıştır.
> `configs/smb.conf.zayif` bilerek güvensizdir; gerçek bir sistemde kullanmayın.

## Laboratuvar

```
 Kali Linux (denetçi)                         Ubuntu Server 26.04.1 + Samba 4.23.6
 192.168.111.132  ─────── VMware NAT ───────▶  192.168.111.137  (smb-server)
                          TCP 445 / 139
```

| Kimlik | Rol |
|---|---|
| anonim | Kimlik bilgisi olmayan herhangi biri |
| `smbuser1` | Yetkili kullanıcı (`smbgrup` üyesi) |
| `smbuser2` | Kısıtlı kullanıcı (grup dışı) |

| Paylaşım | Kasıtlı hata |
|---|---|
| `public` | Anonim okuma + yazma |
| `arsiv` | Anonim okuma (SAHTE müşteri listesi) |
| `ozel` | "Sadece smbgrup icin" ama `valid users` yok |

## Sonuçlar

### Bulgular (düzeltme öncesi)

| ID | Bulgu | Risk | Durum |
|---|---|---|---|
| B1 | `public` paylaşımına anonim okuma + yazma | 🔴 Kritik | ✅ Giderildi |
| B2 | `arsiv` paylaşımından anonim veri okuma | 🟠 Yüksek | ✅ Giderildi |
| B3 | `ozel` paylaşımında grup dışı kullanıcının okuma, yazma ve **başkasının dosyasını silme** yetkisi | 🟠 Yüksek | ✅ Giderildi |
| B4 | Gevşek dosya sistemi izinleri (777, sticky bit yok) | 🟡 Orta | ✅ Giderildi |
| B5 | Var olmayan kullanıcının misafire düşürülmesi (`map to guest = Bad User`) | 🟡 Orta | ✅ Giderildi |
| B6 | NULL session ile kullanıcı listeleme | 🟡 Orta | ✅ Giderildi |
| B7 | SMB imzalama zorunlu değil | 🟡 Orta | ✅ Giderildi |
| B8 | Anonim erişim, başarısız giriş ve dosya işlemleri loglanmıyor | 🟡 Orta | ✅ Giderildi |
| B9 | NULL session ile paylaşım listeleme | 🔵 Düşük | ✅ Giderildi |
| B10 | Gereksiz yüzey (139/tcp, yazıcılar, SMB 2.x, usershare guests) | 🔵 Düşük | ✅ Giderildi |
| B11 | Sürüm bilgisi görünür | ⚪ Bilgi | Kısmen (artık risk) |

### İzin matrisi: önce → sonra

| Kimlik | public | arsiv | ozel |
|---|---|---|---|
| Anonim | ~~oku + yaz~~ → ❌ | ~~oku~~ → ❌ | ❌ → ❌ |
| smbuser1 | → oku + yaz ✅ | yazamaz → oku | oku + yaz → oku + yaz ✅ |
| smbuser2 | → oku (yazamaz) | → oku | ~~oku + yaz + sil~~ → ❌ |

### Öne çıkanlar

- **15 testin 15'i** düzeltme sonrası hedef politikayla uyumlu; yetkili kullanıcının iş akışı bozulmadı.
- Düzeltme öncesi saldırıların **hiçbiri loglanmıyordu**; sonrasında her giriş denemesi
  (kullanıcı, IP, sonuç) ve her dosya işlemi (kullanıcı | IP | paylaşım | işlem) kayıt altında.
- `smbmap`, Bad User testinde **yanlış negatif** verdi; bulgu `smbclient` ile çapraz kontrolde ortaya çıktı.

## Rapor

| Bölüm | İçerik |
|---|---|
| [01 – Laboratuvar kurulumu](docs/01-lab-kurulumu.md) | Topoloji, kurulum, kullanıcılar, paylaşımlar |
| [02 – Metodoloji](docs/02-metodoloji.md) | Kapsam, araçlar, çapraz doğrulama, risk ölçütleri |
| [03 – Bulgular](docs/03-bulgular.md) | B1–B11 ayrıntılı kanıt ve etki |
| [04 – İyileştirme](docs/04-iyilestirme.md) | Yapılan düzeltmeler, önce/sonra testleri, artık riskler |
| [00 – Çalışma günlüğü](docs/00-calisma-gunlugu.md) | Adım adım ham kayıt |

## Repo yapısı

```
├── configs/
│   ├── smb.conf.zayif        # düzeltme öncesi (testparm -s)
│   └── smb.conf.guvenli      # düzeltme sonrası (testparm -s)
├── docs/                     # rapor bölümleri + çalışma günlüğü
└── evidence/
    ├── kurulum/              # kurulum ekran görüntüleri
    ├── once/                 # düzeltme öncesi komut çıktıları
    └── sonra/                # düzeltme sonrası komut çıktıları
```

## Kullanılan araçlar

`nmap` · `smbclient` · `smbmap` · `rpcclient` · `testparm` · `journalctl` · Samba `full_audit`
