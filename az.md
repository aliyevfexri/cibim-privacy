# Cibim məxfilik siyasəti

*7 dekabr 2026-cı ildən qüvvədədir.* [English](README.md)

Cibim ailənin xərclərini və gəlirlərini izləmək üçün tətbiqdir. Onu müstəqil tərtibatçı Fakhri Aliyev hazırlayıb. Bu
səhifə Cibimin məlumatlarınızla nə etdiyini izah edir. Qısaca: daxil etdiyiniz hər şey iPhone-unuzda qalır, nə hesab,
nə də server var və tərtibatçı bunların heç birini görmür.

## Cibimin etmədikləri

- Qeydiyyat, hesab və öz serveri yoxdur. Daxil etdiyiniz heç nə tərtibatçıya göndərilmir.
- Reklam, analitika, xəta hesabatları və heç bir izləmə yoxdur. Tətbiqdə məlumatı haraya isə göndərən kənar kod
  yoxdur.
- Heç bir məlumatı satmır, paylaşmır və icarəyə vermir, çünki verəcək məlumatı yoxdur.
- Süni intellekt funksiyaları yoxdur və heç bir süni intellekt xidmətinə (OpenAI, Anthropic, Google və s.) heç nə
  göndərmir. API açarı daxil etmək mümkün deyil.

## Cibimin iPhone-unuzda saxladıqları

Aşağıdakıların hamısı yalnız cihazınızda, tətbiqin öz yaddaşında saxlanır (Cibimin ana ekran vidcetləri balansı və
bugünkü xərcləri göstərə bilsin deyə, onlarla ortaqdır):

- əməliyyatlarınız: məbləğlər, tarixlər, kateqoriyalar, mağazalar, qeydlər, hər xərcin kimin üçün olduğu;
- hesablarınız (yazsanız, bank mesajı düzgün hesaba aid edilsin deyə kartın son dörd rəqəmi də), onların
  valyutaları və daxil etdiyiniz məzənnələr, kateqoriyalar, şəxslər, borclar, kreditlər və ödəniş xatırlatmaları;
- foto kitabxananızdan şəxslər üçün seçdiyiniz şəkillər;
- skan etdiyiniz qəbzlərdən oxunan mallar;
- yapışdırdığınız və ya Shortcuts-dan göndərdiyiniz bank mesajları, siz onları təsdiqləyənə və ya ötürənə qədər;
- mövzu, dil və tətbiq kilidi kimi ayarlarınız.

Cibimi silsəniz, bunların hamısı iPhone-unuzdan silinir.

Daha bir şey tətbiqin yaddaşında yox, iPhone-unuzun Keychain-ində saxlanır: Cibimdən ilk dəfə istifadə etdiyiniz
tarix. O, nə vaxtsa ödənişli funksiyalar əlavə olunsa, Cibimi erkən istifadə edənləri tanımaq üçündür. Bu, yalnız
tarixdir, heç yerə göndərilmir və Keychain tətbiqdən asılı olmadığı üçün Cibimi silib yenidən quraşdırsanız da qalır.

## Ehtiyat nüsxələr

Ehtiyat nüsxəni açsanız, Cibim hər gecə **sizin seçdiyiniz** qovluğa, məsələn iCloud Drive-dakı və ya iPhone-dakı
qovluğa ehtiyat fayl yazır və orada son yeddisini saxlayır. Tərtibatçı o qovluğu görə bilməz. Qovluq iCloud
Drive-dadırsa, faylı Apple [öz məxfilik siyasətinə](https://www.apple.com/legal/privacy/) uyğun saxlayır. Ehtiyat
nüsxəni istənilən vaxt söndürə və faylları silə bilərsiniz.

## Cibimin internetlə göndərdikləri

### Qəbzlər

Qəbzin QR kodunu skan edəndə və ya fiskal ID-sini yazanda Cibim Azərbaycanın vergi xidmətindən
(`monitoring.e-kassa.gov.az`) həmin qəbzin şəklini istəyir. Sorğuda yalnız fiskal ID olur, vergi xidmətinin öz saytının
göndərdiyi sorğunun eynisi. Adınız, hesabınız, məbləğ və ya sizinlə bağlı başqa heç nə göndərilmir. Vergi xidmətinin
sorğularla nə etdiyi onun öz şərtləri ilə tənzimlənir. Qəbzi vergi xidmətinin saytında açmağı seçsəniz, o, brauzerinizdə
açılır.

Cibimdə başqa heç nə internetdən istifadə etmir.

## Kamera, mikrofon, nitq, Face ID və bildirişlər

Cibim bunları yalnız onlara ehtiyacı olan funksiyadan istifadə edəndə istəyir. İmtina edə və ya fikrinizi istənilən
vaxt iPhone-un Ayarlarında dəyişə bilərsiniz.

- **Kamera**: qəbzin QR kodunu skan etmək və ya qəbzin şəklini çəkmək üçün. Mətni iPhone-unuzda Apple-ın daxili mətn
  tanıma sistemi oxuyur. Yalnız mallar saxlanır, şəkil saxlanmır.
- **Mikrofon və nitqin tanınması**: əməliyyatı səslə əlavə edəndə Apple-ın nitq tanıma sistemi dediyinizi mətnə
  çevirib əməliyyatı doldurur. iPhone-unuz bunu cihazın özündə edə bilirsə, belə də edir. Əks halda səsi Apple
  [öz məxfilik siyasətinə](https://www.apple.com/legal/privacy/) uyğun emal edir. Cibim heç bir səs yazısı saxlamır və
  dediklərinizi heç kimə göndərmir.
- **Face ID və ya Touch ID**: tətbiq kilidi açıq olanda. Yoxlamanı iOS edir və Cibimə yalnız uğurlu olub-olmadığını
  bildirir. Cibim üzünüzün və ya barmaq izinizin məlumatlarını heç vaxt almır.
- **Bildirişlər**: axşam xatırlatması və ödəniş xatırlatmaları kimi açdığınız xatırlatmalar. Onlar iPhone-unuzda
  planlaşdırılır, serverə heç nə göndərilmir.

## İxrac

CSV faylı ixrac edəndə Cibim onu iPhone-unuzda yaradır və haraya gedəcəyini siz seçirsiniz: qovluq və ya paylaşdığınız
tətbiq. Bundan sonra onunla nə olacağı göndərdiyiniz yerdən asılıdır.

## Uşaqlar

Cibim uşaqlar üçün nəzərdə tutulmayıb və heç kimdən məlumat toplamır.

## Dəyişikliklər

Bu siyasət dəyişsə, yeni versiya yeni tarixlə bu səhifədə yerləşdiriləcək. Cibim heç nə toplamadığı üçün dəyişiklik
yalnız yeni funksiya ilə bağlı ola bilər və bu barədə əvvəlcə burada yazılacaq.

## Əlaqə

Bu siyasətlə bağlı suallarınızı
[github.com/aliyevfexri/cibim-privacy/issues](https://github.com/aliyevfexri/cibim-privacy/issues) ünvanında issue
açaraq verə bilərsiniz.
