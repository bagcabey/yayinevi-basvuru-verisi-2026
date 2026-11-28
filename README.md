# Türkiye'de Yayınevlerine Dosya Başvurusu: 72 Yayınevinin Koşulları (2026)

Türkiye'deki 68 yayınevinin dışarıdan kitap dosyası kabul koşullarını derleyen açık veri seti. Her kayıt yayınevinin kendi sitesindeki başvuru sayfasından elle kontrol edildi (kontrol tarihi: 22 Kasım 2026).

**Raporun tamamı ve yöntem:** [Yayınevi Başvuru Raporu 2026 · Editör Bakış](https://www.xn--editrbak-q4a80d0p.com/yayinevi-basvuru-raporu-2026/)

**Yayınevlerini karşılaştırmak için:** [Yayın Yolu yayınevi dizini](https://www.xn--editrbak-q4a80d0p.com/yayin-yolu/yayinevleri/)

## Öne çıkanlar

- 68 yayınevinin **61'i (%90)** dışarıdan dosya kabul ediyor; **12'si (%18)** ücretli ya da yazar katkılı modelle çalışıyor.
- Dosya kabul edenlerin **23'ü** olumsuz dönüş konusunda kısıt yazıyor: **14'ünde** olumsuz dönüş yapılmıyor (sessizlik ret demek), **9'unda** dönüş var ama gerekçe yok.
- Geleneksel yayınevlerinde en sık bildirilen cevap süresi **1–3 ay**.

## Sürüm notu

- **28 Kasım 2026:** 4 yayınevi kendi talebiyle veri setinden çıkarıldı; kayıt sayısı 72'den 68'e indi. Rapordaki oranlar 22 Kasım 2026 tarihli 72 kayıtlık ilk sürümden hesaplanmıştır.
- **22 Kasım 2026:** İlk sürüm (72 kayıt).

## Dosyalar

| Dosya | İçerik |
|---|---|
| `yayinevleri-2026.csv` | 68 kayıt, UTF-8 (Excel uyumlu BOM) |
| `yayinevleri-2026.json` | Aynı veri, JSON |

## Alanlar

| Alan | Açıklama |
|---|---|
| `yayinevi`, `site`, `sehir` | Kurum adı, web sitesi, şehir |
| `dosya_kabul` | `evet` / `hayır` / `belirsiz` |
| `model` | `geleneksel` ya da `ucretli_veya_yazar_katkili` |
| `basvuru_yolu` | form, e-posta, posta (birden çok olabilir) |
| `istenen_belgeler`, `turler` | `;` ile ayrılmış liste |
| `cevap_suresi` | Yayınevinin bildirdiği süre (bildirmediyse boş) |
| `olumsuz_donus_politikasi` | `donus_yok`, `gerekce_yok`, `belirtilmemis` |
| `basvuru_sayfasi` | Bilginin alındığı sayfa (doğrulamak için) |
| `kontrol_tarihi` | Son kontrol tarihi |

Veri seti yalnız kurumların herkese açık bilgilerini içerir; kişi adı ya da kişisel iletişim bilgisi yoktur. Koşullar değişebilir: göndermeden önce `basvuru_sayfasi` adresinden güncel hâlini okuyun. Hata ya da güncelleme için bir issue açabilirsiniz.

## Lisans ve atıf

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr). Kaynak gösterilerek serbestçe kullanılabilir:

> Editör Bakış (2026). *Türkiye'de Yayınevlerine Dosya Başvurusu: 72 Yayınevinin Koşulları.* https://www.xn--editrbak-q4a80d0p.com/yayinevi-basvuru-raporu-2026/
