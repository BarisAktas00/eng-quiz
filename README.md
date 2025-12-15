# 🎓 English Vocabulary Learning System

Modern ve profesyonel bir İngilizce kelime öğrenme ve quiz uygulaması.

## ✨ Özellikler

### 🤖 AI-Powered Çeviri Sistemi
- **Otomatik Çeviri**: Sadece İngilizce kelimeyi girin, sistem otomatik olarak Türkçe çevirisini üretir
- **Örnek Cümle Üretimi**: Her kelime için gerçek kullanım örneği içeren cümleler
- **Çoklu API Desteği**:
  - OpenAI GPT API (Opsiyonel - En kaliteli sonuçlar)
  - MyMemory Translation API (Ücretsiz - Varsayılan)
  - 120+ kelimelik yerleşik sözlük (Offline çalışma)

### 🎯 İki Farklı Quiz Modu
1. **Normal Flash Card Quiz**: Tüm kelimeleri bir kez sorar, sonunda skor gösterir
2. **Perfect Mode**: Tüm kelimelere doğru cevap verene kadar devam eder

### 🎨 Profesyonel Tasarım
- Modern split-screen layout (50/50 bölünmüş ekran)
- Sol panel: Kontrol merkezi (koyu mavi gradient)
- Sağ panel: Kelime koleksiyonu (beyaz, temiz tasarım)
- Responsive tasarım (mobil uyumlu)
- Smooth animasyonlar ve geçişler

## 🚀 Kullanım

### Kurulum
1. `index.html` dosyasını tarayıcınızda açın
2. Hazır! Kurulum gerektirmez

### Kelime Ekleme
1. Sol panelde "English Word" alanına bir kelime yazın (örn: "beautiful")
2. Enter tuşuna basın veya "Add to Vocabulary" butonuna tıklayın
3. Sistem otomatik olarak:
   - Türkçe çevirisini bulacak
   - Örnek cümle oluşturacak
   - Sağ paneldeki listeye ekleyecek

### Quiz Başlatma
1. **En az 4 kelime** ekleyin
2. İki seçenekten birini seçin:
   - **Start Flash Card Quiz**: Normal mod
   - **Perfect Mode**: Mükemmellik modu (tümünü doğru yapana kadar)

## 🔧 API Konfigürasyonu (Opsiyonel)

### OpenAI API Kullanımı
Daha kaliteli çeviri ve örnek cümleler için OpenAI API kullanabilirsiniz:

1. `index.html` dosyasını bir metin editörü ile açın
2. JavaScript bölümünde şu satırları bulun:
```javascript
const OPENAI_API_KEY = ''; // Buraya OpenAI API key ekleyebilirsiniz (opsiyonel)
const USE_OPENAI = false; // true yaparsanız OpenAI kullanılır
```
3. API key'inizi ekleyin ve `USE_OPENAI` değerini `true` yapın
4. Dosyayı kaydedin

### OpenAI API Key Alma
1. https://platform.openai.com/ adresine gidin
2. Hesap oluşturun veya giriş yapın
3. API Keys bölümünden yeni bir key oluşturun
4. Key'i kopyalayın ve yukarıdaki adımları izleyin

**Not**: OpenAI API ücretlidir, ancak yeni kullanıcılar için deneme kredisi mevcuttur.

## 📊 Özellikler Detay

### Yerleşik Sözlük
Uygulama 120+ yaygın İngilizce kelime içerir:
- Temel kelimeler (hello, book, water, vb.)
- Fiiller (work, play, eat, vb.)
- Sıfatlar (beautiful, happy, big, vb.)
- Zaman ifadeleri (today, tomorrow, vb.)
- Aile kelimeleri (mother, father, vb.)

### API Önceliklendirme
1. Önce yerleşik sözlükte aranır (hızlı, offline)
2. Yoksa OpenAI API kullanılır (USE_OPENAI = true ise)
3. Yoksa MyMemory API kullanılır (ücretsiz, varsayılan)

### Quiz Sistemi
- Random soru sırası
- 4 şıklı çoktan seçmeli
- Doğru cevap → Yeşil
- Yanlış cevap → Kırmızı + doğru cevap yeşil gösterilir
- Progress bar ile ilerleme takibi
- Detaylı sonuç ekranı

## 🎮 Quiz Modları

### Normal Mod
- Tüm kelimeler 1 kez sorulur
- Doğru/yanlış sayısı tutulur
- Sonunda toplam skor gösterilir

### Perfect Mod (Mükemmellik Modu)
- Yanlış cevaplanan kelimeler tekrar sorulur
- Tüm kelimelere doğru cevap verilene kadar devam eder
- Gerçek öğrenmeyi teşvik eder

## 🌐 Tarayıcı Desteği
- Chrome / Edge (Önerilen)
- Firefox
- Safari
- Opera

## 💡 İpuçları
1. Quiz başlatmadan önce en az 4-5 kelime ekleyin
2. Düzenli olarak pratik yapın
3. Perfect Mode ile gerçek öğrenme sağlayın
4. Yerleşik sözlükteki kelimeleri kullanarak başlayın

## 🔒 Gizlilik
- Tüm veriler tarayıcınızda saklanır
- API kullanıldığında sadece kelime gönderilir
- Kişisel bilgi paylaşılmaz

## 📝 Lisans
Bu proje eğitim amaçlı geliştirilmiştir. Ücretsiz kullanabilirsiniz.

## 🤝 Katkıda Bulunma
Hata bildirimleri ve öneriler için issue açabilirsiniz.

---

**Geliştirici Notu**: Uygulama tek bir HTML dosyası olarak tasarlanmıştır. Herhangi bir sunucu veya ek kurulum gerektirmez.

