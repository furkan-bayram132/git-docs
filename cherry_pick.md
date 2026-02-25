Aşağıda, Antigravity editöründe öğrendiğin ve terminalde uyguladığın tüm süreci kapsayan profesyonel bir Markdown rehberi hazırladım. Bu içeriği bir `.md` dosyasına yapıştırıp az önce kurduğumuz **Markdown All in One** eklentisiyle (`Ctrl + Shift + V`) formatlı şekilde görüntüleyebilirsin.

---

# Git Cherry-Pick Rehberi: Nokta Atışı Commit Taşıma

Bu doküman, bir branch'teki (dal) tüm geçmişi birleştirmeden (merge yapmadan), sadece istediğimiz spesifik bir değişikliği (`commit`) başka bir dala nasıl güvenle taşıyacağımızı açıklar.

## 1. Cherry-Pick Nedir?

`cherry-pick`, bir daldaki belirli bir commit'i alıp, mevcut bulunduğunuz dalın en üstüne kopyalayan bir "yama" (patch) işlemidir.

* **Merge'den Farkı:** Tüm ağaçları (tree) ve geçmişi birleştirmez; sadece seçilen commit'teki dosya değişikliklerini getirir.
* **Avantajı:** `main` dalına sadece ihtiyacınız olan temiz kodu aktarmanızı sağlar, gereksiz ara commit'leri bulaştırmaz.

---

## 2. Temel Kullanım Adımları

### Adım 1: Commit ID'sini Bulma

Değişikliğin olduğu branch'e giderek hedef commit'in hash kodunu (ID) kopyalayın.

```bash
git log --oneline

```

### Adım 2: Hedef Branch'e Geçme

Değişikliği aktarmak istediğiniz ana dala geçiş yapın.

```bash
git checkout main

```

### Adım 3: İşlemi Uygulama

Kopyaladığınız ID'yi kullanarak commit'i çekin.

```bash
git cherry-pick <commit-id>

```

---

## 3. Conflict (Çakışma) Durumları

Eğer hedef daldaki bir dosya silinmişse veya aynı satırlar farklıysa Git süreci durdurur.

### "Deleted by us" Hatası Ne Demek?

Sizin `main` dalınızda bir dosya silinmiş, ancak cherry-pick yaptığınız commit bu dosyada bir değişiklik içeriyorsa bu uyarıyı alırsınız.

### Terminalden Çözüm Yolları:

* **Dosyayı silinmiş tutmak için:**
```bash
git rm <dosya_adi>

```


* **Gelen dosya halini kabul etmek için:**
```bash
git add <dosya_adi>

```


* **Süreci tamamlamak için:**
```bash
git cherry-pick --continue

```


* **İşlemi iptal edip başa dönmek için:**
```bash
git cherry-pick --abort

```



---

## 4. İpucu: No-Commit Modu

Eğer commit'in direkt geçmişe işlenmesini istemiyor, önce dosyaları incelemek istiyorsanız şu komutu kullanın:

```bash
git cherry-pick -n <commit-id>

```

Bu sayede değişiklikler "Staging Area"ya (index) gelir ama henüz commit atılmamış olur.

---

**Not:** Bu rehberi Antigravity üzerinde hazırladığın `commit.md` dosyasının içine kaydedebilirsin. Başka bir Git senaryosu (örneğin `rebase` veya `stash`) için de benzer bir doküman hazırlamamı ister misin?