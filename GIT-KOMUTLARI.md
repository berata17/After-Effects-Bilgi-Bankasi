# Git ve GitHub uygulama adımları

Terminali Vault klasöründe açın.

```bash
git init
git add .
git commit -m "İlk bilgi bankası yapısı oluşturuldu"
git branch -M main
```

GitHub'da boş bir repository oluşturun. GitHub'ın verdiği URL'yi kullanın:

```bash
git remote add origin https://github.com/KULLANICI-ADIN/after-effects-bilgi-bankasi.git
git push -u origin main
```

Yeni dal ve birleştirme örneği:

```bash
git switch -c yeni-animasyon-notlari
# Obsidian'da yeni not ekleyin veya bir notu geliştirin
git add .
git commit -m "Animasyon teknikleri notu geliştirildi"
git push -u origin yeni-animasyon-notlari
git switch main
git merge yeni-animasyon-notlari
git push
```

> `KULLANICI-ADIN` ve repository URL'sini kendi GitHub hesabınıza göre değiştirin.
> GitHub'da Pull Request de açabilirsiniz. Branch ve merge işlemlerini gerçekten yapıp geçmiş ekran görüntüsünü sunuma ekleyin.
