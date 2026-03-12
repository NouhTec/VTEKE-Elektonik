# VETEKE ELEKTRONİK MAAŞ HESAPLAMA SİSTEMİ

Türkçe dilinde, modern ve profesyonel bir maaş hesaplama sistemi. Çalışanların aylık maaşlarını hızlı, güvenilir ve şeffaf bir şekilde hesaplamak için tasarlanmıştır.

## 🎯 Özellikler

- **Gerçek Zamanlı Hesaplama**: Veri girişi yapıldıkça hesaplamalar anında güncellenir
- **Detaylı Raporlama**: Her hesaplamanın bileşenleri adım adım gösterilir
- **PDF Dışa Aktarma**: Hesaplama sonuçlarını PDF olarak indirebilirsiniz
- **Türkçe Arayüz**: Tamamen Türkçe dilinde kullanıcı dostu arayüz
- **Profesyonel Tasarım**: Modern ve güvenilir görünüş
- **Responsive Tasarım**: Mobil, tablet ve masaüstü cihazlarda mükemmel çalışır

## 📊 Hesaplama Özellikleri

### Temel Bilgiler
- Aylık net maaş
- Günlük ve saatlik ücret hesaplaması
- Ay ve yıl seçimi

### Çalışma Günleri
- Ayda kaç iş günü olduğunun hesaplanması (Cumartesi ve Pazar hariç)
- Absans günlerinin çıkarılması
- Resmi tatil günlerinin dikkate alınması

### Ek Çalışma
- Ek çalışma günleri (1 gün = 9 saat)
- Ek çalışma saatleri
- Ek çalışma ücreti (1.5x saatlik ücret)

### Ödenekler
- Günlük ulaştırma ödeneği (varsayılan: 168 ₺)
- Günlük yemek ödeneği (varsayılan: 225 ₺)
- Ek çalışma günlerinde de ödeneğin hesaplanması

### Kesintiler
- Gün cinsinden absans kesintileri
- Saat cinsinden absans kesintileri

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- Node.js 18+
- pnpm (veya npm/yarn)

### Yerel Geliştirme

```bash
# Bağımlılıkları yükle
pnpm install

# Geliştirme sunucusunu başlat
pnpm dev

# Tarayıcıda http://localhost:3000 adresini ziyaret et
```

### Üretim Derlemesi

```bash
# Üretim için derle
pnpm build

# Derleme sonuçlarını kontrol et
pnpm preview
```

## 📦 Vercel'e Dağıtım

### Adım 1: GitHub'a Yükle
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/veteke-maas-hesaplama.git
git push -u origin main
```

### Adım 2: Vercel'e Bağla
1. [Vercel](https://vercel.com) adresine git
2. GitHub hesabınla giriş yap
3. "New Project" seçeneğini tıkla
4. `veteke-maas-hesaplama` reposunu seç
5. Ayarları onayla ve "Deploy" tıkla

### Adım 3: Konfigürasyon
Vercel otomatik olarak `vercel.json` dosyasını okuyacak ve doğru ayarlarla dağıtacaktır.

## 🛠️ Teknoloji Stack

- **Frontend**: React 19 + TypeScript
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui
- **PDF Export**: jsPDF + html2canvas
- **Build Tool**: Vite
- **Package Manager**: pnpm

## 📁 Proje Yapısı

```
client/
├── public/              # Statik dosyalar
├── src/
│   ├── components/      # Reusable bileşenler
│   │   ├── SalaryInputForm.tsx
│   │   └── SalaryResults.tsx
│   ├── lib/             # Yardımcı fonksiyonlar
│   │   ├── salaryCalculator.ts
│   │   └── pdfExport.ts
│   ├── pages/           # Sayfa bileşenleri
│   │   └── Home.tsx
│   ├── App.tsx          # Ana uygulama
│   ├── main.tsx         # Entry point
│   └── index.css        # Global stiller
├── index.html           # HTML şablonu
└── package.json         # Bağımlılıklar
```

## 🎨 Tasarım Felsefesi

Uygulama, **Modern Profesyonel İş Yönetimi** felsefesine dayanır:

- **Şeffaflık ve Kontrol**: Her hesaplama adım adım görülür
- **Verimlilik**: Hızlı veri girişi ve gerçek zamanlı hesaplama
- **Güvenilirlik**: Profesyonel görünüş ve tutarlı tasarım
- **Erişilebilirlik**: Net bilgi hiyerarşisi

### Renk Paleti
- **Ana Renk**: Derin Mavi (#1e40af) - Güven ve profesyonellik
- **Vurgu Rengi**: Yeşil (#16a34a) - Başarı ve pozitif sonuçlar
- **Uyarı Rengi**: Turuncu (#ea580c) - Dikkat gerektiren bilgiler

### Tipografi
- **Başlıklar**: Poppins Bold - Modern ve profesyonel
- **Gövde Metni**: Inter Regular - Okunabilir ve nötr

## 📝 Kullanım Örneği

1. **Temel Bilgileri Girin**:
   - Ay ve yıl seçin
   - Aylık net maaşı girin
   - Ödenekleri ayarla (isteğe bağlı)

2. **Detayları Ekleyin**:
   - Ek çalışma günü/saati
   - Absans günü/saati
   - Resmi tatil günleri

3. **Sonuçları Görün**:
   - Hesaplama özeti
   - Çalışma günleri detayı
   - Ek çalışma ve ödenekler
   - Kesintiler
   - **Toplam Maaş**

4. **Raporu İndir**:
   - "PDF Rapor İndir" butonuna tıkla
   - Detaylı rapor indirilecektir

## 🐛 Bilinen Sorunlar

Şu anda bilinen sorun bulunmamaktadır.

## 📞 Destek

Sorunlar veya öneriler için lütfen bir issue açınız.

## 📄 Lisans

MIT License - Detaylar için LICENSE dosyasına bakınız.

## 👨‍💼 Geliştirici

VETEKE ELEKTRONİK MAAŞ HESAPLAMA SİSTEMİ © 2026

---

**Not**: Bu sistem, Türkiye'deki maaş hesaplama standartlarına uygun olarak tasarlanmıştır. Hesaplamalar bilgi amaçlıdır ve resmi muhasebe işlemleri için bağlayıcı değildir.
