# Kler Cloner

`Kler Cloner - Developed by klerlow.exe` (PyInstaller / Python 3.10) dosyasından statik bytecode analiziyle çıkarılmış Python kaynak kodu.

> **Orijinal geliştirici notu:** Betik içinde `Developed by: klerlow#9005` ibaresi yer almaktadır.

---

## Özellikler

- **Sunucu bilgisi:** Hedef sunucu adını ve ikonunu (`icon_url`) kaynak sunucudan kopyalar.
- **Rol klonlama:** Hedef sunucudaki `@everyone` dışındaki rolleri siler; kaynak sunucudaki rolleri izin, renk, `hoist` ve `mentionable` ayarlarıyla yeniden oluşturur.
- **Kategori ve kanal klonlama:** Mevcut kanalları siler, kategorileri ve metin/ses kanallarını isim eşleştirmesiyle oluşturur.
  - Metin kanalları: `position`, `topic`, `slowmode_delay`, `nsfw`, `overwrites`
  - Ses kanalları: `position`, `bitrate`, `user_limit`, `overwrites`
- **Emoji metotları:** `Clone` sınıfında `emojis_delete` ve `emojis_create` metotları tanımlıdır, ancak `on_ready` akışı içinde çağrılmazlar.
- **Çapraz platform temizleme:** Windows'ta `cls`, diğer sistemlerde `clear` ve ANSI temizleme kullanır.

---

## Gereksinimler

Bu betik eski **`discord.py` 1.x** API'sini (`bot=False`, `icon_url`, `emoji.url.read()`) kullanır. Güncel `discord.py` 2.x ile uyumlu **değildir**.

- **Python:** `3.10` önerilir (orijinal `.exe` Python 3.10 ile paketlenmiştir)
- **Paketler:**
  - `discord.py==1.7.3`
  - `colorama`
  - `psutil` *(betikte import edilir)*

Kurulum:

```bash
pip install discord.py==1.7.3 colorama psutil
```

---

## Kullanım

```bash
python "Kler Cloner - Developed by klerlow.py"
```

Program çalıştırıldığında sırasıyla şu bilgileri ister:

1. **Tokeninizi Girin** *(kullanıcı / self token)*
2. **Kopyalayacağınız Sunucu IDsini Girin** *(kaynak sunucu)*
3. **Yapıştıracağınız Sunucu IDsini Girin** *(hedef sunucu)*

---

## Bilinen Notlar / Orijinal Davranış

Kaynak kod orijinal bytecode'dan birebir çıkarıldığı için aşağıdaki detaylar olduğu gibi korunmuştur:

- `Clone.roles_create`, `categories_create` ve `channels_create` izin eşleştirmesini ID yerine **rol/kategori adına göre** (`discord.utils.get(..., name=...)`) yapar.
- `categories_create` hata mesajında orijinal kodda geçen `"Kategori Silinirken Hata Oluştu:"` yazısı yer alır.
- `on_ready` sonunda `client.close()` satırı `await` edilmeden çağrılır.
- Rate-limit (`429`) gecikme yönetimi ve JSON yedekleme özelliği bulunmaz.

---

## Dosya Bilgisi (Kaynak `.exe`)

| Alan | Değer |
|---|---|
| Dosya | `Kler Cloner - Developed by klerlow.exe` |
| SHA-256 | `1E886AEC89DEE2B72E76443BEFFD56C9081A665647ACC29EFCEDA02BBBF89AEF` |
| Boyut | `11,502,931` bayt |
| Paketleyici | PyInstaller (Python 3.10, x64) |
| Derleme tarihi (UTC) | `2022-07-20T09:43:55.000Z` |

---

## Sorumluluk Reddi

Bu depo yalnızca eğitim, inceleme ve kendi sunucularınız üzerinde test/yedekleme amaçlıdır. Kullanıcı token'ı (`bot=False`) kullanımı Discord Hizmet Şartları'na (ToS) aykırıdır; doğacak sorumluluk kullanıcıya aittir.
