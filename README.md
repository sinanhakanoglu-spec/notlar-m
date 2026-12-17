# Notlarım

Kişisel not sitesi: klasörler, filtreler, arama, sabitleme, yapıldı/yapılmadı ve gün sayacı.
Notlar Supabase'de saklanır; bilgisayarda ve telefonda aynı notlar görünür.

## Kurulum

### 1. Supabase (notların saklandığı yer)
1. https://supabase.com adresinde hesap aç ve **New project** ile bir proje oluştur
   (ad: `notlarim`, bölge: Avrupa, örneğin Frankfurt).
2. Soldaki menüden **SQL Editor**'ü aç, `supabase.sql` dosyasının içeriğini yapıştır, **Run**'a bas.
3. **Authentication > Users > Add user > Create new user**: kendi e-posta adresini ve bir şifre yaz,
   **Auto Confirm User** kutusunu işaretle.
4. **Authentication > Sign In / Providers** (ya da Settings) bölümünde **Allow new users to sign up**
   seçeneğini kapat. Böylece senden başka kimse hesap açamaz.
5. **Project Settings > API** (ya da Data API) bölümündeki **Project URL** ve **anon public**
   (ya da publishable) anahtarını `config.js` dosyasına yaz.

### 2. GitHub Pages (sitenin adresi)
Depoda **Settings > Pages > Build and deployment** bölümünde kaynak olarak
**Deploy from a branch**, dal olarak `main` ve klasör olarak `/ (root)` seç.
Birkaç dakika sonra site `https://KULLANICI_ADIN.github.io/DEPO_ADI/` adresinde açılır.

### 3. Masaüstüne / ana ekrana ekleme
- **iPhone (Safari):** Siteyi aç → Paylaş düğmesi → **Ana Ekrana Ekle**.
- **Android (Chrome):** Siteyi aç → sağ üstteki üç nokta → **Ana ekrana ekle** ya da **Uygulamayı yükle**.
- **Bilgisayar (Chrome / Edge):** Siteyi aç → adres çubuğundaki yükleme simgesi ya da menü →
  **Uygulama olarak yükle**. Masaüstünde ve başlat menüsünde kısayolu olur.

Her cihazda bir kez giriş yapman yeter; cihaz seni hatırlar.
İnternet yokken yaptığın değişiklikler o cihazda bekler, bağlantı gelince gönderilir.
