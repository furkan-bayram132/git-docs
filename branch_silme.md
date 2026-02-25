Artık projende kullanmadığın veya işi bitmiş dalları temizlemek, deponun (repo) düzenli kalması için çok önemlidir. Git'te dalları silmek için yerel ve uzak sunucu bazlı farklı komutlar kullanılır.

İşte Antigravity'de `branch_silme.md` adıyla kaydedebileceğin kapsamlı rehber:

---

# Git: Branch (Dal) Silme ve Temizleme Rehberi

Bir özellik geliştirildiğinde ve `main` dalı ile birleştirildiğinde, o dalın (branch) görev süresi dolar. Bu dalları silmek hem kafa karışıklığını önler hem de `git branch` çıktısını temiz tutar.

## 1. Yerel Branch Silme (Local)

Kendi bilgisayarındaki bir dalı silmek için şu komutları kullanabilirsin. **Not:** Silmek istediğin dalın üzerinde olmamalısın. Önce başka bir dala (örn: `main`) geçiş yapmalısın.

### A. Güvenli Silme (`-d`)

Eğer dalı `main` ile birleştirdiysen (merge) Git bu dalı güvenle silmene izin verir.

* **Komut:** `git branch -d branch_adi`
* **Neden kullanılır?** Henüz birleşmemiş kodları yanlışlıkla silmeni engellemek için Git bir güvenlik kontrolü yapar.

### B. Zorla Silme (`-D`)

Eğer dalın içindeki kodları birleştirmeden, her şeyiyle çöpe atmak istiyorsan bu komutu kullanırsın.

* **Komut:** `git branch -D branch_adi`
* **Neden kullanılır?** Deneme yaptığın ve artık ihtiyacın olmayan, birleşmemiş dalları temizlemek için.

---

## 2. Uzak Sunucudaki Branch'i Silme (Remote)

GitHub, GitLab gibi sunuculardaki bir dalı silmek için "push" komutunu `--delete` parametresiyle kullanırız.

* **Komut:** `git push origin --delete branch_adi`
* **Sonuç:** Bu komut sadece sunucudaki dalı siler; senin bilgisayarındaki yerel kopya (eğer silmediysen) durmaya devam eder.

---

## 3. Hayalet Dalları Temizleme (Pruning)

Bazen takım arkadaşların sunucudan bir dalı siler ama sen `git branch -a` yazdığında o dalı hala `remotes/origin/branch_adi` olarak görmeye devam edersin. Bu "hayalet" bağlantıları temizlemek için:

* **Komut:** `git fetch --prune` (veya kısaca `git fetch -p`)
* **Ne işe yarar?** Sunucuda artık var olmayan dalların senin yerelindeki referanslarını temizler.

---

## 4. Özet Tablo

| Amacı                                              | Komut                           |
| -------------------------------------------------- | ------------------------------- |
| **Yerel dalı sil (birleşmişse)**                   | `git branch -d <ad>`            |
| **Yerel dalı zorla sil (birleşmese de)**           | `git branch -D <ad>`            |
| **Uzak sunucudaki dalı sil**                       | `git push origin --delete <ad>` |
| **Sunucuda silinmiş dalları yerelden temizle**     | `git fetch --prune`             |
| **Hangi dallar silinebilir gör (merge edilenler)** | `git branch --merged`           |

---

### Önemli Hatırlatma

> **Asla `main` veya `master` dalını silmeye çalışma!** Genellikle bu dallar "protected" (korumalı) durumdadır ve silinmesi tüm projeyi tehlikeye atar.

Bu rehberle Git kütüphaneni tamamlamış olduk. Antigravity'de şu an aktif olarak silmek istediğin eski dallar var mı? `git branch` yazarak listeye bakıp bu komutları deneyebilirsin.