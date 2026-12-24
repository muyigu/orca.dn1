---
name: repo-tanitici
description: >-
  Bir yazılım reposunu, kodu hiç bilmeyen birine kısa ve net Türkçe ile tanıtır:
  proje ne işe yarıyor, ana klasörler neler, nereden okumaya başlanır, nasıl
  kurulur ve nasıl katkı verilir. Kullanıcı bir repo, zip ya da GitHub linki verip
  "bu ne", "nasıl çalışıyor", "yapısını anlat", "nereden başlayayım" dediğinde
  kullan. Tek bir dosya ya da fonksiyon sorulduğunda kullanma; o zaman doğrudan
  o koda bak ve cevap ver.
---

# Repo tanıtıcı

Amaç: kullanıcı beş dakikada projenin ne olduğunu, nasıl düzenlendiğini ve ilk
adımda ne yapacağını anlamalı. Ayrıntıya değil, haritaya odaklan.

## 1. Önce oku, sonra anlat

Şu dosyalara bu sırayla bak. Hepsini baştan sona okuma, sadece ilk bölümleri yeter:

1. `README.md`: Proje ne yapıyor, kimin için yapılmış?
2. `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod` vb.: Proje adı,
   sürümü, dili ve çalıştırma komutları.
3. `docs/ARCHITECTURE.md` ya da benzeri bir mimari belge: Parçalar birbirine
   nasıl bağlanıyor?
4. `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`: Projede çalışma kuralları.
5. Kök dizindeki klasörler ve `skills/`, `.github/` gibi özel klasörler.

Büyük repolarda tüm dosyaları listeleme. Önce `ls` ile kökteki klasörlere bak, gerekirse
bir seviye daha in.

## 2. Anlatım sırası

1. **Tek cümlelik tanım:** Proje ne yapıyor? Adını, sürümünü ve lisansını ekle.
2. **Ne işe yarıyor:** En fazla üç madde.
3. **Klasör haritası:** "Klasör | İçinde ne var" tablosu. En önemli 6–8 klasörü
   yaz, geri kalanları atla.
4. **Nereden başlamalı:** Okunacak ilk bir iki dosyanın yolu.
5. **Kullanmak için:** Hazır bir sürüm varsa onu öner. Kaynak koddan derlemeyi
   sadece kullanıcı isterse anlat.
6. **Değiştirmek için:** Fork, dal (branch), pull request akışı ve projenin
   kendi kuralları (`AGENTS.md`, `CONTRIBUTING.md`).

Sonunda kullanıcıya bir sonraki adım için iki üç seçenek sun.

## 3. Üslup

- Kısa ve düz Türkçe kullan. Teknik terimin ilk geçtiği yerde parantez içinde
  açıkla, örneğin "dal (branch)".
- Kullanıcının daha önce konuştuğu kavramları (repo, skill vb.) projedeki somut
  örneklerle bağla.
- Kullanıcı mobildeyse anlatımı bir iki ekranda bitir.

## Tuzaklar

- Belgede yazmayan bir şeyi tahmin etme. Emin değilsen "görünüşe göre" de ya da
  hangi dosyaya bakılacağını söyle.
- Zip olarak indirilmiş repolarda git geçmişi yoktur. Değişiklik yapılacaksa
  kullanıcıyı fork almaya yönlendir.
- Monorepo'larda (birden fazla uygulama içeren repolar) her alt projeyi ayrı bir
  satırda göster, hepsini tek bir proje gibi anlatma.
