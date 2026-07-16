# BARON v5 Firebase

Bu sürüm gerçek Firebase Authentication ve Cloud Firestore kullanır.

## Çalıştırma
`index.html` dosyasına doğrudan çift tıklamayın. Klasörde CMD açın:

```bash
python -m http.server 8000
```

Tarayıcıda `http://localhost:8000` adresini açın.

## Giriş
Firebase Console > Authentication > Users bölümünde oluşturduğun e-posta ve şifreyi kullan.

İlk giriş yapan kullanıcı için `users/{uid}` profili otomatik oluşturulur:
- role: admin
- schoolId: main-school

## Kayıt ol
Genel kayıt ol ekranı yoktur. Yeni hesapları yalnızca admin, Kullanıcı Yönetimi ekranından oluşturur.

## Firestore kurallarını yayınlama

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only firestore:rules
```

## Hosting

```bash
firebase deploy --only hosting
```
