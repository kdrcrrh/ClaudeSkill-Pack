# Mobil Uygulama Projesi – Konuşma Aktarımı

Bu dosya, Claude ile yapılan ilk planlama konuşmasının tamamını ve bir sonraki adımı içerir.
Yeni bir oturumda bu dosyayı Claude'a vererek kaldığınız yerden devam edebilirsiniz.

---

## 1. Kısa özet (yeni oturum için)

- **Hedef:** Android ve iOS'ta çalışan bir mobil uygulama.
- **Roller:** Claude hem **proje yöneticisi** hem **geliştirici** olarak çalışacak.
- **Kullanıcı:** Bu alanda yeni. Süreç adım adım, birlikte ve sade ilerleyecek.
- **Ana kural:** Uygulama yapay zekâ ile yapılacak, ama hiçbir parçası yapay zekâ olmadan anlaşılamayacak veya değiştirilemeyecek kadar karmaşık olmayacak. Sonraki tüm düzenlemeler elle de yapılabilmeli.
- **Önerilen teknoloji:** React Native ile Expo, düz JavaScript, az bağımlılık, VS Code.
- **Konuşma tarzı tercihi:** Kısa mesajlar. Her seferinde tek adım ve tek soru. Uzun öneri listeleri yok.
- **Şu anki durum:** Aşama 0 (Fikir ve kapsam) başlamak üzere.
- **Sıradaki soru:** **Uygulama ne yapacak?**

---

## 2. Sadelik ilkeleri

| İlke | Pratikte anlamı |
|---|---|
| Yaygın, standart araçlar | Expo (React Native) ve düz JavaScript. Bol Türkçe ve İngilizce kaynak var. |
| Az bağımlılık | Sadece gerçekten gereken kütüphaneler eklenir. Her birinin neden eklendiği yazılır. |
| Sihir yok | Otomatik kod üretici, gizli yapılandırma veya "akıllı" soyutlama kullanılmaz. Kod uzun ama açık olur. |
| Tahmin edilebilir klasörler | `ekranlar/`, `bilesenler/`, `veri/` gibi açık isimler. Her ekran tek dosya. |
| Türkçe açıklamalar | Önemli her dosyanın başında "bu dosya ne yapar" notu bulunur. |
| Ücretsiz editör | Her şey VS Code ile açılıp düzenlenebilir. |
| Belgeler | `NASIL-YAPILIR.md`: yeni ekran ekleme, metin değiştirme, derleme gibi işlerin adım adım tarifi. |

---

## 3. Yol haritası

Her aşamanın sonunda onay alınır. Onay gelmeden sonraki aşamaya geçilmez.

0. **Fikir ve kapsam:** Uygulama ne yapacak? İlk sürümde ne olacak? Sonunda 1 sayfalık proje tanımı çıkar. ← **ŞU AN BURADAYIZ**
1. **Ekran taslakları:** Hangi ekranlar olacak, aralarında nasıl geçiş yapılacak. Kod yazılmaz.
2. **İskelet:** Boş ama çalışan uygulama. Telefonda Expo Go ile açılır. Bilgisayar kurulum rehberi hazırlanır.
3. **Özellikler:** Her özellik ayrı küçük bir adım olarak yapılır, test edilir ve gösterilir.
4. **Test ve cilalama:** Hata düzeltme, görsel iyileştirme, ikon ve açılış ekranı.
5. **Yayın:** Android ve iOS derlemeleri, mağaza hesapları, metinler, gönderim.
6. **Devir:** Uygulamayı elle güncelleme rehberleri.

### Aşama 0'da sorulacaklar (sırayla, tek tek)
1. Uygulama ne yapacak?
2. Kim kullanacak?
3. Kullanıcı girişi gerekiyor mu?
4. Veriler sadece telefonda mı duracak, yoksa internette mi?
5. Ödeme veya abonelik olacak mı?
6. Kodlama deneyiminiz var mı?

---

## 4. Kim ne yapacak?

**Claude:**
- Proje kurulumu ve tüm uygulama kodu
- Gerekirse backend (Node.js veya Python, ya da Firebase veya Supabase)
- Testler ve web önizlemesi
- Android derlemesi
- iOS derlemesi: Expo'nun bulut derleme servisi (EAS Build) ile Mac olmadan
- GitHub'a commit ve push

**Kullanıcı:**
- Apple Developer hesabı (yıllık 99 $)
- Google Play Console hesabı (tek seferlik 25 $)
- Kendi telefonunda test (Expo Go uygulamasıyla)
- Mağaza gönderimi ve onay süreci (metinleri Claude hazırlayabilir)
- İsteğe bağlı: logo ve marka görselleri

---

## 5. Konuşmanın tam metni

**Kullanıcı:**
> Android ve iOS uyumlu bir uygulama üretmek istiyorum bunun ne kadarını yapabiliyorsun

**Claude:**
> Kodun neredeyse tamamını ben yazabilirim. Sizin yapmanız gerekenler hesap açmak, cihazda test etmek ve mağazaya yükleme onayları gibi birkaç adımla sınırlı. (Ayrıntılar yukarıda, "Kim ne yapacak?" bölümünde.) Hızlı başlamak için React Native ile Expo öneririm. Mac olmadan iOS derlemesi alınabiliyor ve telefonda anında test edilebiliyor.

**Kullanıcı:**
> Öncelikle bu benim için tamamen yeni bir territory. Hem aşama aşama ilerlemek hem de deneyimli bir project manager desteğine ihtiyacım var, hem kodlama hem project manager olmalısın. Yaptığımız uygulama yapay zeka ile yapılmış olacak ama hiç yapay zeka kullanılmadan yapılmasını sağlayacak araçlar ve yazılımlara uyumlu olacak, çünkü yapıldıktan sonraki aşamalarda bütün düzenlemelerin ve ekleme çıkarmaların manuel olarak da yapılabilir olmasını istiyorum. Bir yapay zekanın kolayına gelecek karmaşıklıkta olmasın hiçbir parçası.

**Claude:**
> Anlaştık. İki rolü birlikte üstleniyorum. Kural: Uygulamanın hiçbir parçası yapay zekâ olmadan anlaşılamayacak veya değiştirilemeyecek kadar karmaşık olmayacak. (Sadelik ilkeleri ve yol haritası yukarıda, 2. ve 3. bölümlerde.)

**Kullanıcı:**
> Ön çalışma niteliğindeki tüm aşamaları kademe kademe birlikte geliştirelim. Bu akşam müsait olduğumda seninle bir görüşmede ilk çalışmalara başlayalım. Her yeni mesajımda aklına gelen tüm önerileri bir çırpıda uzun uzun yazmana gerek yok, aşama aşama ve birlikte inşa ederek ilerleyelim. Bazı durumlarda senin sadece ilk cümlenle ilgili bir mesaj yazma gereği duyuyorum, böyle olduğunda mesajın devamını boşu boşuna yazmış oluyorsun, buna gerek yok.

**Claude:**
> Anlaşıldı, bundan sonra kısa yazıp tek seferde tek adım ilerleyeceğim. Akşam görüştüğümüzde ilk soruyla başlarız: **Uygulama ne yapacak?**

**Kullanıcı:**
> Bu konuşmayı yerele taşıyacağım, bir dosya hazırla, kopyaladığımda her şey oraya transfer olsun.

**Claude:**
> Bu dosyayı hazırladı.

---

## 6. Yeni oturumda başlarken Claude'a yazılacak mesaj

```
Bu dosyayı oku: proje/KONUSMA-AKTARIM.md
Kaldığımız yerden devam edelim. Sen hem proje yöneticisi hem geliştiricisin.
Kısa yaz, tek seferde tek adım ilerle. İlk soru: Uygulama ne yapacak?
```
