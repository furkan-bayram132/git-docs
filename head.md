**Git – HEAD, Index (Staging Area) ve Working Tree, Commit Geçişleri, Staged / Unstaged İşlemleri**  
*(Bu metni bir `git_tutorial.txt` dosyasına kaydedebilirsiniz.)*

---

# 1. HEAD – Şu anki commit’in işaretçisi
- **Tanım:** `HEAD`, şu anki branch (dal) işaretçinizdır.  
- **Nerede Saklanır?** `.git/HEAD` dosyasında bir referans (`ref: refs/heads/main`) ya da doğrudan bir SHA‑1 bulunur.  
- **Detached HEAD:** `git checkout <commit‑hash>` ile doğrudan bir commit’e geçildiğinde `HEAD` bir branch yerine o commit’in SHA‑1’ini tutar.  
- **Örnekler**
  ```bash
  git checkout main          # HEAD → refs/heads/main
  git checkout a1b2c3d4e5f6  # HEAD → a1b2c3d4e5f6 (detached)
  ```

# 2. Index (Staging Area) – Commit öncesi geçici alan
- **Tanım:** `Index`, **staging area** olarak da adlandırılır; **commit oluşturulmadan önce dosyaların geçici olarak toplandığı alandır.  
- **Nerede Saklanır?** `.git/index` adlı ikili bir dosyada tutulur.  
- **Nasıl Çalışır?**  
  - `git add <dosya>` → dosyanın **şu anki çalışma‑dizini** (working tree) hâli, index’e kopyalanır.  
  - `git status` “Changes to be committed” kısmı, index’teki (staged) dosyaları listeler.  
- **Commit İşlemi:** `git commit` komutu, **index’in içeriğini** bir **tree** nesnesine dönüştürür, ardından yeni bir **commit** nesnesi oluşturur.  
- **Temizleme:** `git reset` (varsayılan `--mixed`) veya `git restore --staged <dosya>` komutları, index’i boşaltarak dosyaları **unstaged** hâle getirir.

# 3. Working Tree – Çalışma dizinindeki gerçek dosyalar
- **Tanım:** Dosyaların fiziksel hâli, değişiklikli (modified) veya yeni (untracked) olabilir.  
- **İlişki:** `git add` ile değişiklikler index’e taşınır; `git commit` ile index’in içeriği HEAD’e (yeni commit) eklenir.

# 4. HEAD ↔ Index ↔ Working Tree akışı
```
Working Tree  --(git add)-->  Index (Staging Area)  --(git commit)-->  HEAD (son commit)
```
1. **Çalışma dizini → git add → Index** (staged)  
2. **Index → git commit → HEAD** (yeni commit)  

# 5. Commit Geçişleri
- **Branch geçişi:** `git checkout <branch>` / `git switch <branch>`  
  - `HEAD` yeni branch’e taşınır, çalışma dizini ve index branch’in son commit’ine göre güncellenir.  
- **Detached HEAD:** `git checkout <commit>` → `HEAD` doğrudan commit SHA‑1’i tutar.  
- **Merge:** `git merge <branch>` → `HEAD`’in işaret ettiği commit, diğer branch’in tree’sini birleştirir.  

# 6. Staged → Unstaged (Index → Working Tree) işlemleri
- **Tek dosya:**  
  ```bash
  git restore --staged <dosya>   # eski: git reset HEAD <dosya>
  ```
- **Tüm staged dosyalar:**  
  ```bash
  git restore --staged .   # veya   git reset
  ```
- Bu komutlar **index’i boşaltır**, çalışma dizini aynı kalır (değişiklikler hâlâ dosyalarda bulunur).

# 7. Unstaged → Staged (Working Tree → Index) işlemleri
- **Tek dosya:** `git add <dosya>`  
- **Tüm değişiklikli dosyalar:** `git add .`  

# 8. Değişiklikleri tamamen geri almak
- **İndex ve çalışma dizinini HEAD’e geri döndürmek (tüm yerel değişiklikler kaybolur):**  
  ```bash
  git reset --hard HEAD
  ```
- **Untracked dosyaları ve dizinleri silmek:**  
  ```bash
  git clean -fd
  ```

# 9. Stash – Geçici saklama
- **Sadece unstaged kısmı saklamak (index kalır):**  
  ```bash
  git stash push -k   # -k == --keep-index
  ```
- **Saklanan değişiklikleri geri almak:**  
  ```bash
  git stash pop
  ```

# 10. Özet Tablosu
| İşlem | Etkiledği Bölüm | Açıklama |
|------|----------------|----------|
| `git checkout <branch>` / `git switch <branch>` | HEAD + Working Tree + Index | HEAD’i yeni branch’e taşır, dizin ve index’i branch’in son commit’ine göre günceller. |
| `git add <dosya>` | Working Tree → Index | Dosyayı staged hâle getirir. |
| `git restore --staged <dosya>` / `git reset HEAD <dosya>` | Index → Working Tree | Dosyayı unstaged hâle alır. |
| `git commit` | Index → HEAD | Index’in içeriğiyle yeni commit oluşturur. |
| `git reset --hard HEAD` | Index + Working Tree → HEAD | Tüm yerel değişiklikleri siler, HEAD’in hâline geri döndürür. |
| `git stash` | Working Tree + Index → Stash | Değişiklikleri geçici olarak saklar. |
| `git stash pop` | Stash → Working Tree + Index | Saklanan değişiklikleri geri alır. |

---

**Kullanım Örneği (Tam Akış)**
```bash
# 1. Değişiklik yap, dosyaları ekle (stage)
git add src/app.js src/util.js

# 2. Durumu kontrol et
git status   # "Changes to be committed:"

# 3. Tüm staged dosyaları unstaged hâle al
git restore --staged .   # aynı git reset

# 4. Tekrar kontrol et
git status   # "Changes not staged for commit:"

# 5. İstediğin dosyaları tekrar stage et ve commit oluştur
git add src/app.js
git commit -m "Update app logic"

# 6. Değişiklikleri uzaktaki repoya gönder
git push origin main
```

---

**Bu metni bir metin dosyasına kaydetmek için:**
1. Metni seçin ve kopyalayın.  
2. Notepad, VS Code, Sublime Text vb. bir editör açın.  
3. Yapıştırın.  
4. `git_tutorial.txt` adıyla **UTF‑8** kodlamasıyla kaydedin.  

--- 

*Başka bir konuda yardımcı olabilir miyim?*