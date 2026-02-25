Bu rehber, Git kullanıcılarının en çok kafasını karıştıran iki temel işlem olan **Merge** ve **Rebase** arasındaki farkları, avantajları ve ne zaman hangisini seçmen gerektiğini detaylandırır.

Bunu Antigravity'de `merge_vs_rebase.md` olarak kaydedip Markdown önizlemesiyle (`Ctrl + Shift + V`) inceleyebilirsin.

---

# Git Dünyasında Karar Anı: Merge mü, Rebase mi?

Git'te bir daldaki (branch) değişiklikleri ana dala aktarmanın iki ana yolu vardır. Her ikisi de aynı sonucu (kodun birleşmesini) hedefler ama bunu yapış yolları ve oluşturdukları tarihçe (history) tamamen farklıdır.

## 1. Git Merge (Birleştirme)

Merge, iki farklı dalın geçmişini birbirine "bağlayan" bir işlemdir.

* **Nasıl Çalışır:** İki dalın en son commit'lerini (ipuçlarını) alır ve bunları birleştiren yeni bir **"Merge Commit"** oluşturur.
* **Tarihçe:** Dallanmış ve sonra birleşmiş bir ağaç yapısı oluşturur. Geçmiş olduğu gibi korunur; neyin ne zaman, hangi dalda yapıldığı açıkça görülür.

**Artıları:**

* **Gerçekçidir:** Projenin gerçek tarihçesini olduğu gibi yansıtır.
* **Güvenlidir:** Mevcut commit'leri değiştirmez, sadece yenisini ekler.

**Eksileri:**

* **Karmaşıklık:** Çok fazla branch ve merge olduğunda `git log` çıktısı "tren rayı" gibi karmaşık ve okunması zor hale gelebilir.

---

## 2. Git Rebase (Yeniden Temellendirme)

Rebase, bir daldaki tüm commit'leri "kesip", başka bir dalın ucuna "yapıştırmak" gibidir.

* **Nasıl Çalışır:** Senin dalındaki commit'leri geçici bir yere alır, ana dalın (`main`) en güncel halini senin dalına getirir ve senin commit'lerini sırayla bu yeni ucun üzerine tek tek uygular.
* **Tarihçe:** Tertemiz, doğrusal (lineer) bir çizgi oluşturur. Sanki tüm geliştirme en başından beri `main` üzerinde yapılmış gibi görünür.

**Artıları:**

* **Temiz Tarihçe:** Gereksiz "Merge branch 'X' into 'Y'" mesajlarını yok eder.
* **Kolay Takip:** Proje geçmişini okumak ve hataları (`bisect`) bulmak çok daha kolaydır.

**Eksileri:**

* **Altın Kural İhlali:** Eğer bir commit'i sunucuya (`origin`) gönderdiysen (push), onu asla rebase yapmamalısın. Başkalarının çalışma geçmişini bozarsın.
* **Conflict Yönetimi:** Çakışma çıkarsa her commit için tek tek çözmek zorunda kalabilirsin.

---

## 3. Karşılaştırma Tablosu

| Özellik            | Git Merge                          | Git Rebase                                       |
| ------------------ | ---------------------------------- | ------------------------------------------------ |
| **İşlem Tipi**     | Birleştirme (Merging)              | Yeniden Konumlandırma (Moving)                   |
| **Commit Yapısı**  | Yeni bir "Merge Commit" oluşturur. | Commit'leri yeniden yazar, ID'lerini değiştirir. |
| **Geçmiş (Log)**   | Karmaşık ama tam tarihçeyi korur.  | Temiz ve dümdüz bir çizgi oluşturur.             |
| **Çakışma Çözümü** | Bir kez çözülür ve bitirilir.      | Her bir commit için sırayla çözülebilir.         |
| **Kullanım Alanı** | Ortak dallar (main, develop) için. | Kişisel yerel branch'leri temizlemek için.       |

---

## 4. Ne Zaman Hangisini Kullanmalı?

### ✅ Merge Kullan, Eğer:

* Projenin tarihçesinin **tam olarak** nasıl geliştiğini görmek istiyorsan.
* Takım olarak paylaşılan, üzerinde başkalarının da çalıştığı bir branch'i güncelliyorsan.

### ✅ Rebase Kullan, Eğer:

* Kendi yerel branch'inde çalışıyorsan ve `main`'den gelen güncellemeleri almak istiyorsan.
* Proje geçmişinin tertemiz görünmesini istiyorsan.
* Bir pull request açmadan önce kendi commit'lerini düzenlemek (squash yapmak) istiyorsan.

---

### Altın Kuralı Unutma:

> **Asla** `origin/main` gibi paylaşılan dallarda rebase yapma! Eğer kod sunucuya gittiyse, her zaman **Merge** yolunu seç.

Bu karşılaştırmayı kullanarak ekibiniz için en uygun yöntemi seçebilirsin. İstersen bir sonraki adımda `rebase` sırasında çıkan çakışmaları nasıl çözeceğimizi detaylandırabilirim?