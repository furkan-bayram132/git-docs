Uzak sunucunun (GitHub, GitLab vb.) adresi değiştiğinde veya projenizi başka bir depoya taşımak istediğinizde `origin` URL'sini değiştirmek oldukça basittir.

İşte bu süreci anlatan Markdown rehberin:

---

# Git: Uzak Sunucu (Origin) URL Değiştirme Rehberi

Bu rehber, mevcut projenizin bağlı olduğu uzak sunucu adresini nasıl güncelleyeceğinizi açıklar.

## 1. Mevcut Adresi Kontrol Etme

Önce projenizin şu an hangi adrese bağlı olduğunu teyit edin:

```bash
git remote -v

```

Bu komut, hem okuma (fetch) hem de yazma (push) için kullanılan URL'leri listeler.

---

## 2. URL Değiştirme Komutu

Adresi güncellemek için `set-url` komutunu kullanırız:

```bash
git remote set-url origin <yeni_url_adresi>

```

**Örnek:**

```bash
git remote set-url origin https://github.com/kullanici/yeni-depo.git

```

---

## 3. Değişikliği Doğrulama

Komutu uyguladıktan sonra adresin başarıyla değişip değişmediğini tekrar kontrol edin:

```bash
git remote -v

```

---

## 4. Özel Durum: URL Değil de İsim Değiştirmek İsterseniz

Eğer `origin` ismini (takma adını) başka bir şeyle (örneğin `upstream`) değiştirmek isterseniz şu komutu kullanın:

```bash
git remote rename origin upstream

```

### Önemli Notlar:

* **Kimlik Doğrulama:** URL'yi değiştirdikten sonra ilk `push` veya `pull` işleminizde Git sizden yeni sunucu için kullanıcı adı ve şifre (veya SSH anahtarı) isteyebilir.
* **HTTPS vs SSH:** Eğer SSH anahtarı kullanıyorsanız URL `git@github.com:...` şeklinde, şifre kullanıyorsanız `https://github.com/...` şeklinde başlamalıdır.

Bu rehberi de diğer `.md` dosyalarının arasına ekleyerek Git dokümantasyonunu tamamlayabilirsin. Başka bir Git komutu veya Antigravity ayarı hakkında yardımcı olmamı ister miydin?