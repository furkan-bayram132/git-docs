Harika bir fikir. Git'in en kritik iki kurtarıcı özelliği olan **Rebase** (Geçmişi Düzenleme) ve **Stash** (Değişiklikleri Kenara Atma) için de profesyonel bir Markdown rehberi hazırladım.

Bu içeriği de Antigravity üzerinde bir `.md` dosyasına kaydedebilirsin.

---

# Git İleri Seviye: Rebase ve Stash Rehberi

Bu doküman, Git üzerinde çalışma alanınızı temiz tutmanızı ve karmaşık çakışmaları (conflict) daha profesyonelce yönetmenizi sağlayan iki temel aracı açıklar.

---

## 1. Git Stash: Değişiklikleri "Kenara Atmak"

Çalışmanız henüz bitmediyse ama acilen başka bir branch'e (dala) geçmeniz gerekiyorsa, `stash` yaparak yarım kalan işlerinizi güvenli bir kutuya koyabilirsiniz.

### Temel Komutlar:

* **Mevcut işi gizle (kenara koy):**
```bash
git stash

```


* **Gizlenen işleri listele:**
```bash
git stash list

```


* **En son gizlediğin işi geri getir ve kutudan çıkar:**
```bash
git stash pop

```


* **İşi geri getir ama kutuda bir kopyası kalsın:**
```bash
git stash apply

```



**Ne zaman kullanılır?**

> Bir hata (bug) çıktı ve acilen `main`'e geçip düzeltmen lazım, ama şu anki branch'inde her yer darmadağın. Commit atmak istemiyorsan `stash` yap, git işini çöz, sonra geri dönüp `pop` ile kaldığın yerden devam et.

---

## 2. Git Rebase: Geçmişi Yeniden Yazmak

`rebase`, bir daldaki değişiklikleri başka bir dalın **en güncel halinin üzerine** yeniden oturtur. Merge'den farkı, karmaşık "Merge Commit" düğümleri oluşturmamasıdır; sanki tüm çalışmaları en başından beri o dalda yapmışsınız gibi düz bir çizgi oluşturur.

### Temel Kullanım (Kendi Branch'ini Güncelleme):

1. Kendi branch'indeyken (örneğin `feature`):
```bash
git rebase main

```


2. Eğer çakışma (conflict) çıkarsa, dosyaları düzelt ve:
```bash
git add <dosya_adi>
git rebase --continue

```


3. Vazgeçmek istersen:
```bash
git rebase --abort

```



**Merge vs Rebase:**

* **Merge:** Geçmişi olduğu gibi korur, "X branch'i Y ile birleşti" diye yeni bir kayıt oluşturur (Ağaç dallanır).
* **Rebase:** Geçmişi temizler, senin commit'lerini alır ve ana dalın en ucuna kopyalar (Ağaç düz bir çizgi kalır).

---

## 3. İnteraktif Rebase (Commit Düzenleme)

Yaptığın son 3 commit çok dağınık veya mesajları hatalıysa bunları tek bir commit'te birleştirebilirsin (Squash):

```bash
git rebase -i HEAD~3

```

Açılan ekranda şunları yapabilirsin:

* **pick:** Commit'i tut.
* **reword:** Commit mesajını değiştir.
* **squash:** Bu commit'i bir öncekiyle birleştir (3 dağınık commit'i tek bir temiz commit yapar).

---

### Altın Kural:

> **Asla** başkalarının da kullandığı ortak (public) bir branch'te (örneğin `main`) **Rebase** yapmayın! Rebase sadece kendi yerel branch'lerinizdeki geçmişi temizlemek içindir.

---

Bu rehberle birlikte Git'in en güçlü araçlarını elinin altına almış oldun. Antigravity'de bu komutları terminalden denerken bir sorun yaşarsan (özellikle `rebase` sırasında), yine buradayım!