# Cibim məxfilik siyasəti

*5 dekabr 2026-cı ildən qüvvədədir.* [English](README.md)

Cibim ailənin xərclərini və gəlirlərini izləmək üçün tətbiqdir. Onu müstəqil tərtibatçı Fakhri Aliyev hazırlayıb. Bu
səhifə Cibimin məlumatlarınızla nə etdiyini izah edir. Qısaca: daxil etdiyiniz hər şey iPhone-unuzda qalır, nə hesab,
nə də server var və tərtibatçı bunların heç birini görmür.

## Cibimin etmədikləri

- Qeydiyyat, hesab və öz serveri yoxdur. Daxil etdiyiniz heç nə tərtibatçıya göndərilmir.
- Reklam, analitika, xəta hesabatları və heç bir izləmə yoxdur. Tətbiqdə məlumatı haraya isə göndərən kənar kod
  yoxdur.
- Heç bir məlumatı satmır, paylaşmır və icarəyə vermir, çünki verəcək məlumatı yoxdur.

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

### Mühasib NurAI (yalnız onu qursanız)

**Hazırda App Store versiyasında yoxdur.** App Store-dakı versiyada NurAI-ın süni intellekt funksiyaları və Azərbaycan dilini süni intellektlə eşitmək söndürülüb: API açarı əlavə etmək olmur və süni intellekt provayderinə heç nə göndərilmir. Onun səhifəsində yalnız iPhone-unuzun özünün hesabladıqları görünür. Bu bölmənin qalanı onlar qayıdanda necə işləyəcəklərini təsvir edir.

NurAI xərcləriniz barədə hesabatlar yazan və suallarınıza cavab verən istəyə bağlı köməkçidir. O, yalnız Anthropic
(Claude), OpenAI (ChatGPT) və ya Google (Gemini) xidmətindən **öz** API açarınızı yapışdırdıqdan və göndərdiklərinə
razılıq verdikdən sonra işləyir. Bundan sonra ondan nəsə soruşanda və ya o, hesabat yazanda Cibim məlumatlarınızın
xülasəsini iPhone-dan birbaşa seçdiyiniz modelin provayderinə (`api.anthropic.com`, `api.openai.com` və ya
`generativelanguage.googleapis.com`), oradakı öz hesabınızla göndərir: balanslar, planlaşdırılmış ödənişlər, borclar və
kreditlər, büdcələriniz (hər birinin kateqoriyaları, limiti, xərclənən məbləğ və qurulan xəbərdarlıqlar), son altı ayın kateqoriyalar üzrə xərcləri, son 60 günün qeydləri (məbləğ, tarix, mağaza, kateqoriya, hesab,
kim üçün olduğu, etiketlər və qeydlər), təsdiq gözləyən və vergi və ya komissiyası olan, yaxud planlaşdırılmış ödənişə və
ya borcun qaytarılmasına oxşayan bank ödənişlərinin adı və məbləği, Cibim-in tanımağı öyrəndiyi ödənişlər, skan edilmiş çeklərin məhsulları, yadda saxlamağı xahiş etdikləriniz və
söhbət. Onun köməkçisini də açsanız, skan etdiyiniz çek şəkilləri və telefonun səhv eşitdiyi səsli cümlələr oxunmaq
üçün köməkçinin provayderinə göndərilir. **NurAI ilə ağıllı təxmin** açıqdırsa (Ayarlar > Tez əlavə və şablonlar) və
köməkçi qurulubsa, adi seçimləri hələ aydın olmayan kateqoriyanı seçəndə kateqoriya, indiyədək yazılan mağaza və məbləğ,
həmçinin həmin kateqoriya üçün son seçimləriniz (alt kateqoriyalar, kimin üçün olduğu, etiketlər və mağazalar, adları ilə)
köməkçinin provayderinə göndərilir ki, qeydin kimin üçün olduğunu və etiketlərini təxmin etsin; Cibim-in tanımadığı çek sətirləri üçün isə mağaza və həmin sətirlərin adları göndərilir ki, onların nə olduğunu təklif etsin. Adi seçimlərinizin NurAI-sız
öyrənilməsi yalnız iPhone-unuzda baş verir və heç nə göndərmir. Bank mesajları, kart rəqəmləri və ehtiyat nüsxələr heç vaxt göndərilmir.
Tərtibatçı bunların heç birini almır. Hər provayder onları öz məxfilik siyasəti və API şərtlərinə uyğun emal edir
([Anthropic](https://www.anthropic.com/legal/privacy), [OpenAI](https://openai.com/policies/privacy-policy),
[Google](https://policies.google.com/privacy)); onların API şərtlərinə görə API məlumatları ilə model öyrədilmir
(Google-da ödənişli açarla). Açarlar iPhone-unuzun Keychain-ində qalır və heç vaxt ehtiyat nüsxəyə düşmür. Göndərməni və
ya açarları istənilən vaxt Ayarlar > NurAI bölməsində söndürə və ya silə bilərsiniz.

### Azərbaycan dilini süni intellektlə eşitmək (yalnız açsanız)

Hazırda App Store versiyasında yoxdur (yuxarıda NurAI bölməsinə baxın).

iPhone-un öz nitq tanıması Azərbaycan dilini bilmir. Ayarlar > NurAI bölməsində **Azərbaycan dilini süni intellektlə
eşit** seçimini açıb göndərilənlərə razılıq versəniz, Azərbaycan dilində hər danışanda (qeyd əlavə edəndə və ya NurAI ilə
danışanda) Cibim dediyinizi yazır və qısa səs yazısını mətnə çevrilmək üçün iPhone-dan birbaşa, **öz** API açarınızla, seçdiyiniz provayderə
göndərir: Google (Gemini, `generativelanguage.googleapis.com`) və ya OpenAI (`api.openai.com`). Adlar düzgün yazılsın
deyə hesab, mağaza, kateqoriya və şəxs adlarınız da onunla gedir. Cibim səs yazısını saxlamır: cavab gələn kimi və ya
cəhd alınmayanda fayl iPhone-unuzdan silinir, tərtibatçı isə onu heç vaxt almır. Provayder səs yazısını öz məxfilik
siyasəti və API şərtlərinə uyğun emal edir ([Google](https://policies.google.com/privacy),
[OpenAI](https://openai.com/policies/privacy-policy)); bu şərtlər göndərilənləri məhdud müddət saxlamağa icazə verir,
API məlumatları ilə isə model öyrədilmir (Google-da ödənişli açarla). Bu seçim siz açana qədər bağlıdır, ilk səs yazısı
göndərilməzdən əvvəl və o biri provayderi seçəndə yenidən soruşur və istənilən vaxt söndürülə bilər. Claude-a
(Anthropic) heç vaxt səs yazısı göndərilmir.

Cibimdə başqa heç nə internetdən istifadə etmir.

## Kamera, mikrofon, nitq, Face ID və bildirişlər

Cibim bunları yalnız onlara ehtiyacı olan funksiyadan istifadə edəndə istəyir. İmtina edə və ya fikrinizi istənilən
vaxt iPhone-un Ayarlarında dəyişə bilərsiniz.

- **Kamera**: qəbzin QR kodunu skan etmək və ya qəbzin şəklini çəkmək üçün. Mətni iPhone-unuzda Apple-ın daxili mətn
  tanıma sistemi oxuyur. Yalnız mallar saxlanır, şəkil saxlanmır.
- **Mikrofon və nitqin tanınması**: əməliyyatı səslə əlavə edəndə Apple-ın nitq tanıma sistemi dediyinizi mətnə
  çevirib əməliyyatı doldurur. iPhone-unuz bunu cihazın özündə edə bilirsə, belə də edir. Əks halda səsi Apple
  [öz məxfilik siyasətinə](https://www.apple.com/legal/privacy/) uyğun emal edir. Cibim heç bir səs yazısı saxlamır.
  NurAI ilə onun düyməsi vasitəsilə danışanda eyni nitq tanıma sistemi sözlərinizi mətnə çevirir və bu mətn, yazdığınız
  mesaj kimi, razılıq verdiyiniz AI provayderinə söhbət mesajı olaraq göndərilir.
  Yalnız Azərbaycan dilini süni intellektlə eşitməyi (yuxarıda) açsanız, cümlə yazılır, seçdiyiniz provayderə
  göndərilir və silinir.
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
