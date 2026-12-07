# تعلّم جزء عمّ | Amme Cüzünü Öğren

[العربية](#ar) · [Türkçe](#tr)

<a id="ar"></a>

## العربية

**تعلّم جزء عمّ** تطبيق ويب تعليمي مبسّط يساعد الأطفال والمبتدئين على قراءة سور جزء عمّ والاستماع إليها وحفظها بصوت الشيخ محمود خليل الحصري، مع تمييز الكلمات بالتزامن مع التلاوة وإمكانية عرض ترجمة معاني الآيات باللغة التركية.

بدأ المشروع كتجربة عملية للاستفادة من واجهة **mp3quran API v4** في بناء تطبيق تعليمي قرآني دون إعداد بيانات التوقيت يدويًا.

### المميزات

- جميع سور جزء عمّ، من النبأ إلى الناس (37 سورة).
- عرض آية واحدة في كل مرة بالرسم العثماني، وفق رواية حفص والعد الكوفي.
- الاستماع إلى تلاوة الشيخ محمود خليل الحصري.
- تمييز الكلمات أثناء التلاوة عند توفر بيانات توقيتها، مع مراعاة تكرار القارئ للكلمات.
- الضغط على كلمة للانتقال إلى بداية نطقها، والتنقل بين الآيات.
- تكرار الآية واختيار سرعة الاستماع العادية أو البطيئة (0.75×).
- عرض ترجمة المعاني بالتركية وإخفاؤها عند الحاجة، مع إظهار المصدر والإصدار والحواشي عند توفرها.
- واجهة عربية متجاوبة، بخط أميري وألوان مائية هادئة مستوحاة من Aqua Splash، مع خيار تكبير الخط.

### التشغيل

لا يحتاج التطبيق إلى تثبيت حزم برمجية أو إعداد خادم خلفي أو مفتاح API.

1. نزّل ملفات المستودع أو استنسخه باستخدام Git.
2. افتح ملف `learn-juz-amma.html` في متصفح حديث مثل Chrome أو Firefox.
3. تأكّد من اتصالك بالإنترنت لجلب النص والتوقيتات والتلاوة والترجمة والخط.

إذا منع المتصفح طلبات الشبكة عند فتح الملف مباشرة، يمكنك تشغيل خادم محلي من مجلد المشروع (يتطلب Python 3):

```bash
python -m http.server 8000
```

ثم افتح [http://localhost:8000/learn-juz-amma.html](http://localhost:8000/learn-juz-amma.html).

### كيف يعمل التطبيق؟

يُبنى التطبيق باستخدام HTML وCSS وJavaScript دون إطار عمل أو عملية بناء. عند اختيار سورة، يطلب ثلاثة موارد من واجهة mp3quran API v4:

| المورد | المسار |
| --- | --- |
| النص القرآني | `/surahs/{n}/text` |
| توقيتات الكلمات | `/recitations/mahmoud-husary/r1/surahs/{n}/word-timings` |
| بيانات التسجيل ورابط الصوت الأصلي | `/recitations/mahmoud-husary/r1/surahs/{n}` |

الرابط الأساسي: `https://api.mp3quran.net/v4`، ويمثل `n` رقم السورة بين 78 و114.

يربط التطبيق رقم الآية ورقم الكلمة بتوقيت بداية النطق ونهايته ورقم التكرار. وعند تشغيل التسجيل، يقارن موضع الصوت الحالي بالتوقيتات بالميلي ثانية لتمييز الكلمة المناسبة. تُتحقق بنية النص ومعرّفات الكلمات قبل استخدامها، ويُعرض تنبيه عند تعذر جلب البيانات أو غياب بعض التوقيتات.

تُجلب ترجمة المعاني التركية عند تفعيل زر `Türkçe meal` من واجهة QuranEnc المستقلة، باستخدام معرّف الترجمة `turkish_rwwad`، ويُتحقق من ارتباطها بالسورة والآية. هذا الخيار يترجم **معاني الآيات**، وليس واجهة التطبيق كاملة.

### المصادر والشكر

| المصدر | الاستخدام |
| --- | --- |
| [mp3quran API v4](https://docs.mp3quran.net/) | النص القرآني والتلاوة وبيانات التوقيت |
| [QuranEnc — مركز رواد للترجمة](https://quranenc.com/tr/browse/turkish_rwwad) | ترجمة معاني القرآن باللغة التركية |
| [خط أميري](https://www.amirifont.org/) | الخط العربي (SIL Open Font License) |
| [مجتمع إتقان لتقنيات القرآن](https://community.itqan.dev/) | التعريف بالواجهة البرمجية وتبادل التجارب التقنية |

الشكر لفريق mp3quran على إتاحة الواجهة البرمجية، ولهادي الأحمد على مشاركة تجربته معها في مجتمع إتقان.

### المساهمة

نرحب بالملاحظات والمساهمات، خصوصًا في تحسين تجربة الأطفال، وإتاحة الاستخدام، ودقة المزامنة، والتوافق مع الأجهزة المختلفة. يمكن فتح Issue أو إرسال Pull Request، مع إرفاق خطوات إعادة إنتاج المشكلة وذكر السورة والآية والجهاز أو المتصفح عند الحاجة.

### تنبيهات ورخصة

- المشروع نموذج تعليمي تجريبي يتطلب اتصالًا بالإنترنت، وليس بديلًا عن التعلّم مع معلّم القرآن.
- توقيتات الكلمات مولّدة آليًا وقد تحتاج إلى مراجعة. تعتمد إمكانية المزامنة على توفر بيانات المصدر ودقتها.
- لا تُعدّل النص القرآني أو ترجمته لمعالجة مشكلات العرض؛ بل تُراجع البيانات مع مصدرها.
- لا توجد رخصة محددة لكود المشروع في الملفات المتاحة لإعداد هذا الدليل. ينبغي تحديد رخصة المستودع ومراجعة شروط استخدام النصوص والتلاوات والترجمات قبل النشر أو إعادة التوزيع؛ فرخصة الخط لا تمتد تلقائيًا إلى بقية الموارد.

---

<a id="tr"></a>

## Türkçe

**Amme Cüzünü Öğren**, çocukların ve başlangıç seviyesindeki öğrencilerin Amme cüzündeki sureleri Şeyh Mahmud Halil el-Husarî'nin tilaveti eşliğinde okumalarına, dinlemelerine ve ezberlemelerine yardımcı olan sade bir eğitim amaçlı web uygulamasıdır. Okunan kelimeleri sesle eş zamanlı olarak vurgular ve isteğe bağlı olarak ayetlerin Türkçe mealini gösterir.

Proje, kelime zamanlamalarını elle hazırlamadan bir Kur'an öğrenme uygulaması geliştirmek için **mp3quran API v4** kullanımını gösteren uygulamalı bir örnek olarak başlamıştır.

### Özellikler

- Nebe suresinden Nâs suresine kadar Amme cüzündeki 37 surenin tamamı.
- Hafs rivayeti ve Kûfe ayet sayımı esas alınarak Osmanî hatla her seferinde bir ayetin gösterilmesi.
- Şeyh Mahmud Halil el-Husarî'nin tilavetini dinleme.
- Zamanlama verileri mevcut olduğunda okunan kelimenin eş zamanlı vurgulanması ve kârinin kelime tekrarlarının dikkate alınması.
- Bir kelimeye tıklayarak ses kaydındaki ilk okunuşuna gitme ve ayetler arasında geçiş yapma.
- Ayeti tekrar etme; normal veya yavaş (0.75×) dinleme hızı.
- Türkçe meali isteğe bağlı gösterme veya gizleme; varsa dipnotları, kaynak ve sürüm bilgisini görüntüleme.
- Amiri yazı tipi, Aqua Splash'ten ilham alan su tonları, büyütülebilir metin ve mobil uyumlu Arapça arayüz.

### Çalıştırma

Uygulama herhangi bir paket kurulumu, arka uç sunucusu yapılandırması veya API anahtarı gerektirmez.

1. Depo dosyalarını indirin veya Git ile klonlayın.
2. `learn-juz-amma.html` dosyasını Chrome veya Firefox gibi güncel bir tarayıcıda açın.
3. Kur'an metni, zamanlama verileri, tilavet, meal ve yazı tipinin yüklenebilmesi için internet bağlantınızın olduğundan emin olun.

Tarayıcı dosya doğrudan açıldığında ağ isteklerini engellerse proje dizininde yerel bir sunucu başlatabilirsiniz (Python 3 gereklidir):

```bash
python -m http.server 8000
```

Ardından [http://localhost:8000/learn-juz-amma.html](http://localhost:8000/learn-juz-amma.html) adresini açın.

### Nasıl çalışır?

Uygulama, herhangi bir çatı veya derleme süreci olmadan HTML, CSS ve JavaScript ile geliştirilmiştir. Bir sure seçildiğinde mp3quran API v4 üzerinden üç kaynak istenir:

| Kaynak | Uç nokta |
| --- | --- |
| Kur'an metni | `/surahs/{n}/text` |
| Kelime zamanlamaları | `/recitations/mahmoud-husary/r1/surahs/{n}/word-timings` |
| Tilavet bilgileri ve orijinal ses kaydı bağlantısı | `/recitations/mahmoud-husary/r1/surahs/{n}` |

Temel API adresi: `https://api.mp3quran.net/v4`. `n`, 78 ile 114 arasındaki sure numarasını ifade eder.

Uygulama ayet ve kelime numaralarını okunuşun başlangıç ve bitiş zamanlarıyla ve tekrar sırasıyla eşleştirir. Ses kaydının mevcut konumunu milisaniye cinsinden zamanlamalarla karşılaştırarak ilgili kelimeyi vurgular. Metnin yapısı ve kelime tanımlayıcıları kullanılmadan önce kontrol edilir. Veriler yüklenemediğinde veya zamanlamalar eksik olduğunda kullanıcı bilgilendirilir.

`Türkçe meal` düğmesi etkinleştirildiğinde meal, bağımsız QuranEnc API'sinden `turkish_rwwad` çeviri anahtarıyla alınır ve sure ile ayet eşleşmesi kontrol edilir. Bu seçenek **ayetlerin Türkçe mealini** gösterir; uygulama arayüzünün tamamını Türkçeye çevirmez.

### Kaynaklar ve teşekkür

| Kaynak | Kullanım |
| --- | --- |
| [mp3quran API v4](https://docs.mp3quran.net/) | Kur'an metni, tilavet ve zamanlama verileri |
| [QuranEnc — Rowad Tercüme Merkezi](https://quranenc.com/tr/browse/turkish_rwwad) | Türkçe Kur'an meali |
| [Amiri yazı tipi](https://www.amirifont.org/) | Arapça yazı tipi (SIL Open Font License) |
| [İtkan Kur'an Teknolojileri Topluluğu](https://community.itqan.dev/) | API'nin tanıtımı ve teknik deneyim paylaşımı |

API'yi kullanıma sunan mp3quran ekibine ve deneyimini İtkan topluluğunda paylaşan Hadi Alahmad'a teşekkür ederiz.

### Katkıda bulunma

Özellikle çocuklara yönelik kullanıcı deneyimi, erişilebilirlik, ses-metin eş zamanlaması ve farklı cihazlarla uyumluluk konularındaki katkılarınızı bekliyoruz. Bir Issue açabilir veya Pull Request gönderebilirsiniz. Hata bildirimlerinde mümkünse sure ve ayet numarasını, cihazı veya tarayıcıyı ve sorunu yeniden oluşturma adımlarını belirtin.

### Notlar ve lisans

- Proje internet bağlantısı gerektiren deneysel bir eğitim uygulamasıdır; bir Kur'an öğretmeninin rehberliğinin yerini tutmaz.
- Kelime zamanlamaları otomatik olarak üretilmiştir ve inceleme gerektirebilir. Eş zamanlama, kaynak verilerin bulunabilirliğine ve doğruluğuna bağlıdır.
- Görüntüleme sorunlarını gidermek amacıyla Kur'an metni veya meal değiştirilmemeli; ilgili kaynak veriler kontrol edilmelidir.
- Bu belge hazırlanırken erişilebilen dosyalarda proje kodu için belirlenmiş bir lisans bulunmamaktadır. Yayımlamadan veya yeniden dağıtmadan önce depo lisansı belirlenmeli ve metin, tilavet ve meal kaynaklarının kullanım koşulları incelenmelidir. Yazı tipi lisansı diğer kaynakları otomatik olarak kapsamaz.
