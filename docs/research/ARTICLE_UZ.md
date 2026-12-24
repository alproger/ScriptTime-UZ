# ScriptTime-UZ: O‘zbek tilida turli yozuvlar bo‘yicha qidiruvda vaqtga moslik va dalil yetarliligi

**Yakhyokhon Kodirov**  
Mustaqil tadqiqot; Farg‘ona shahridagi Prezident maktabi dasturiy ta’minot muhandisi, O‘zbekiston  
[ORCID 0009-0003-5930-8827](https://orcid.org/0009-0003-5930-8827) · 2026-yil 24-dekabr

[English](ARTICLE_EN.md) · [O‘zbekcha](ARTICLE_UZ.md) · [Русский](ARTICLE_RU.md)

*Ilmiy portfolio uchun texnik hisobot; ilmiy taqrizdan o‘tmagan.*

## Annotatsiya

O‘zbek tilidagi normativ-huquqiy hujjatlarni qidirishda so‘zlarning mos kelishi yetarli emas: so‘rov va manba turli yozuvda bo‘lishi, qoidalar esa vaqt o‘tishi bilan o‘zgarishi mumkin. ScriptTime-UZ yozuvni normallashtirish, hujjatning vaqtga mosligi va dalil yetarliligi o‘rtasidagi bog‘liqlikni o‘rganadi. Tadqiqotchi tuzgan 24 ta asosiy savolning 72 ta o‘zaro bog‘liq variantida normallashtirilgan BM25 18 holatda sana bo‘yicha nomuvofiq parchani birinchi o‘ringa chiqardi. Vaqt filtri berilgan metama’lumotlar asosida bu sonni nolga tushirdi, ammo yetarli dalil yo‘q 21 holatning barchasida parcha qaytardi. Savol oilalari bo‘yicha olti retrospektiv qismda tekshirilgan leksik mezon dalilsiz qaytarishlarni 5/21 gacha kamaytirdi, lekin javob berish mumkin bo‘lgan variantlarda to‘g‘ri birinchi natija 48/51 dan 42/51 gacha tushdi. Alohida 282 ta dasturiy chegara ssenariysi ikki marta muvaffaqiyatli bajarildi. LexUZ bilan solishtirilgan 100 ta nomzod savol-javob juftligining 94 tasi mos, oltitasi tahrir talab qilishi qayd etildi; olti taklif alohida savollar to‘plamiga kiritildi. Bu takrorlanadigan dastlabki tajriba natijalaridir, mustaqil tasdiqlangan huquqiy aniqlik bahosi emas.

**Kalit so‘zlar:** o‘zbek NLP, axborot qidiruvi, vaqtga moslik, yozuvlararo normallashtirish, dalil yetarliligi, selektiv qidiruv.

## 1. Tadqiqot muammosi va avvalgi ishlar

O‘zbek matnlari lotin va kirill yozuvlarida, turli imlo va tutuq belgisi variantlarida uchraydi. Normativ hujjat kuchga kirishidan oldin e’lon qilinishi mumkin. Masalan, O‘RQ-1184 2026-yil 21-oktabr sanasi bilan rasmiylashtirilgan va e’lon qilingan, 2027-yil 22-aprel esa kuchga kirish sanasi sifatida belgilangan [1]. E’lon haqidagi so‘rov va amaldagi qoida haqidagi so‘rov turli dalillarni talab qiladi.

BM25 leksik qidiruvning asosiy usullaridan biridir [2]. TimelyRAG o‘zgarib boruvchi hujjatlarda vaqtga doir qidiruvni o‘rganadi [3]; avvalgi ishlar o‘zbek normativ hujjatlarining gibrid qidiruvi va dalil yetishmaganda natija bermaslikni ko‘rib chiqqan [4]. Danielyan va hammualliflar o‘zbek huquqiy RAG tizimini ekspertlar belgilagan qidiruv savollari va savol-javob juftliklari asosida baholagan [5]. Yao va hammualliflar hujjat vakolati, amal sanasi va javobni asoslovchi qoidani farqlaydi [6]. Shu sababli loyiha ilk o‘zbek RAG tizimi yoki yangi reyting arxitekturasi deb da’vo qilmaydi. Hissa — turli yozuvdagi qidiruvda vaqtga moslik bilan dalil yetarliligi o‘rtasidagi tafovutni takrorlanadigan diagnostika asosida ko‘rsatish.

## 2. Materiallar va metodologiya

Tajriba [7] repozitoriy reviziyasiga biriktirilgan. Dastlabki korpus manbasi ko‘rsatilgan 13 ta tadqiqotchi parafrazasi, 24 ta asosiy savol shabloni va har bir savol uchun uchta bog‘liq yozuv variantidan (lotin, o‘zgartirilgan lotin, kirill) iborat. 72 variantdan 51 tasida korpusda tegishli dalil bor, 21 tasida esa dalil yo‘qligi sababli natijadan tiyilish kerak. Bu haqiqiy hayotda huquqiy javob mavjud emasligini anglatmaydi.

Vaqtga moslik foydalanuvchi bergan bilim chegarasi `k` va so‘ralgan sana `t` orqali belgilanadi. E’lon qilingan hujjat uchun dalil `k` sanasigacha mavjud bo‘lishi, amaldagi qoida uchun esa `valid_from ≤ t < valid_to` shartini ham bajarishi kerak (yakun sanasi ko‘rsatilmagan interval faqat ushbu test sharti doirasida ochiq). So‘rov maqsadi tizimga beriladi, avtomatik aniqlanmaydi. Beshta usul xom va normallashtirilgan leksik qidiruvni vaqt filtri bilan va usiz solishtiradi. Normallashtirish rasmiy transliteratsiya standarti emas, evristik usuldir.

Selektiv mezon normallashtirilgan va vaqt bo‘yicha filtrlangan birinchi natijaning BM25 balli, birinchi va ikkinchi natija nisbiy ball farqi hamda nomzodda uchragan noyob normallashtirilgan so‘rov tokenlari ulushini tekshiradi. 180 ta belgilangan chegara kombinatsiyasi savol oilalari bo‘yicha oltita retrospektiv qismda baholandi. Boshqa qismlarda to‘g‘ri dalil va to‘g‘ri tiyilish yig‘indisini maksimal qiluvchi chegaralar tanlandi; tenglikda dalilsiz qaytarishlar va keraksiz tiyilishlar soni kamroq bo‘lgan variant afzal ko‘rildi. Korpus qismlar uchun umumiy.

282 ta dasturiy ssenariy hujjat mavjudligi va amal qilish chegaralarini o‘zgartiradi; huquqiy haqiqat yoki reyting emas, berilgan metama’lumotga ko‘ra korpusga kirish tekshiriladi. `PYTHONHASHSEED=0` va `17` bilan ikki marta bajarildi.

100 juftlikdan iborat alohida manba auditi savol matni, kutilgan javob, manba, tahrir va vaqt chegarasini solishtiradi. Bu savollar 72 variantli baholash tarkibiga kiritilmagan.

## 3. Natijalar

[7] reviziyasida 101 ta avtomatik test muvaffaqiyatli o‘tdi. Beshta qidiruv usulining natijalari quyida. Hit@1, Recall@3 va MRR@3 dalil yo‘q variantda to‘g‘ri bo‘sh natijani ham muvaffaqiyat deb hisoblaydi.

| Usul | Hit@1 | Recall@3 | MRR@3 | Dalilsiz qaytarish | Sana bo‘yicha nomuvofiq birinchi natija |
|---|---:|---:|---:|---:|---:|
| BM25 | 38/72 | 48/72 | 0.5903 | 20/21 | 20/72 |
| Normallashtirilgan BM25 | 42/72 | 51/72 | 0.6435 | 21/21 | 18/72 |
| Normallashtirilgan belgili trigrammalar | 42/72 | 51/72 | 0.6458 | 21/21 | 18/72 |
| BM25 + vaqt filtri | 46/72 | 51/72 | 0.6690 | 18/21 | 0/72 |
| Normallashtirilgan BM25 + vaqt filtri | 48/72 | 51/72 | 0.6852 | 21/21 | 0/72 |

| Natija | Mezon yo‘q | Selektiv mezon |
|---|---:|---:|
| To‘g‘ri birinchi dalil, javobli (n=51) | 48 | 42 |
| Noto‘g‘ri birinchi dalil, javobli (n=51) | 3 | 3 |
| Natijadan tiyilish, javobli (n=51) | 0 | 6 |
| Dalilsiz qaytarish (n=21) | 21 | 5 |
| To‘g‘ri tiyilish, dalil yo‘q (n=21) | 0 | 16 |
| Jami to‘g‘ri qaror (n=72) | 48 | 58 |

Mezon 21 ta dalilsiz qaytarishdan 16 tasini bartaraf etdi (76,2%), ammo oldin to‘g‘ri topilgan olti natijani yo‘qotdi. Uchta noto‘g‘ri javobli natija va beshta dalilsiz qaytarish qoldi. Dasturiy chegara auditi ikki bajarishda ham 282/282 ssenariydan o‘tdi (har bir maqsad bo‘yicha 141 tadan, 146 ta kutilgan kirish va 136 ta chiqish) va bayt darajasida bir xil natija berdi. Bu berilgan metama’lumotlar asosidagi dastur xatti-harakatini tasdiqlaydi.

## 4. 100 ta nomzod savolning manba auditi

2026-yil 24-dekabrdagi auditda **94 ta mos savol-javob juftligi va oltita tahrir talabi** qayd etildi. Bu model aniqligi emas, hujjatlar bilan solishtirish natijasidir. Olti tuzatish yangilangan to‘plamga kiritildi; auditning dastlabki baholari saqlandi. Yangilangan juftliklar mustaqil qayta auditdan o‘tmagan.

| ID | Muammo | Kiritilgan tuzatish |
|---|---|---|
| AL06 | Bilim chegarasi | 21-oktabrdagi e’lon faqat keyingi audit dalili; 20-oktabr qidiruv korpusiga kiritilmaydi. |
| LAB06 | Qonun sanasi | 2022-yil 28-oktabrdagi qonun sanasi parlament qabul sanasidan ajratildi; kodeks 2023-yil 30-aprelda kuchga kirgan. |
| WAT06 | E’lon sanasi | E’lon 2025-yil 30-iyul; 15-sentabr tarixiy so‘rov sanasi. |
| CO05 | Huquqiy shart | 18-modda savoliga narx oshishi yoki iste’molchi huquqlariga zarar oqibati kiritildi. |
| EC01 | Kuchga kirish sanasi | 2022-yil 31-dekabr kuchga kirish sanasi 29-sentabr qonun sanasidan ajratildi. |
| AP03 | Savol qamrovi | Cheklov murojaatga aloqasiz shaxsga emas, murojaatga aloqasiz ma’lumotga tegishli. |

CH03 misolida yangi Mehnat kodeksining 2023-yil 29-aprelda amaldagi qoidasi so‘raladi, ammo kodeks 30-aprelda kuchga kirgan [8]. Vaqt filtri yangi tahrirni to‘g‘ri chiqarib tashlaydi, biroq natijadan tiyilish o‘rniga avvalgi tahrirni qaytaradi. Demak, to‘g‘ri sana kerakli tahrirni kafolatlamaydi.

Korpusda asl hujjat sanasidan keyingi tahrir matnlarini o‘z ichiga olgan boshqaruv va alifbo parafrazalari bor. Boshqaruv parchasining mavjudlik va amal qilish boshini 2025-yil 1-martga ko‘chirish besh usulning umumiy ko‘rsatkichlari va birinchi natijalarini o‘zgartirmadi, ammo to‘qqiz variantda minimal nomzod soni 2 dan 1 gacha, o‘rtacha 6,583 dan 6,417 gacha tushdi. Takrorlash uchun asl reviziya saqlangan. Tarixiy tahrir va hujjat qamrovi, jumladan 214-son qaror [9] va boshqaruv nizomi [10], alohida ahamiyatga ega.

## 5. Muhokama va xulosa

Sana bo‘yicha nomuvofiqlik, vaqtga mos bo‘lsa-da boshqa tahrir yoki mavzu, hamda dalil yetishmasligi uch xil xatodir. Vaqt filtri to‘g‘ri metama’lumotlar bo‘lganda birinchi muammoni bartaraf etadi; selektiv mezon esa qamrov va dalilsiz qaytarish o‘rtasidagi o‘lchanadigan muvozanatni ko‘rsatadi. Kichik tadqiqotchi tuzgan korpus, bog‘liq variantlar, umumiy hujjat oilalari hamda retrospektiv chegaralar natijani umumlashtirishni cheklaydi. 100 juftlikli manba auditi alohida ma’lumot tayyorlash bosqichi, kengaytirilgan model sinovi emas. Zich vektorli qidiruv, o‘qitilgan til modeli yoki ChatGPT, Gemini va Google qidiruvining javob sifati baholanmagan.

Keyingi bosqichda mezonni sozlash ma’lumotlari va yangi hujjat oilalari ajratilib, javob to‘g‘riligi, havola dalili, tarixiy tahrir va asosli tiyilish alohida baholanadi. Ushbu loyiha kelgusi mustaqil tajribalar uchun takrorlanadigan asos bo‘lib, huquqiy maslahat yoki umumiy aniqlik da’vosi emas.

## Takrorlash va tadqiqotga oid izoh

[7] reviziyasidan foydalaning:

```bash
python -m pip install -e .
python -m unittest discover -s tests -v
python -m scripttime evaluate --case challenge
python -m scripttime.audit
```

Qo‘shimcha selektiv mezon va chegara tajribalari texnik hisobotning yordamchi skriptlarida mavjud, biriktirilgan reviziya tarkibida emas. LexUZ auditi va tahrirlangan savollar alohida yozuvlardir. Sun’iy intellekt vositalari manbalarni tekshirish, diagnostik skriptlar va matnni tayyorlashga yordam berdi; muallif manba auditini shaxsan ko‘rib chiqqanini bildirgan. Taqdim etilgan auditda har bir qator bo‘yicha muallif tasdig‘i yoki mustaqil tashqi ekspert annotatsiyasi qayd etilmagan. Inson ishtirokidagi tajriba va tashqi moliyalashtirish da’vo qilinmaydi. Muallif tadqiqot va undagi da’volar uchun javobgardir.

## Manbalar
1. Republic of Uzbekistan. O‘RQ-1184 (21 October 2026), Articles 1 and 4. https://lex.uz/docs/8548754
2. Robertson, S., & Zaragoza, H. (2009). The Probabilistic Relevance Framework: BM25 and Beyond. https://doi.org/10.1561/1500000019
3. Nam, Y. et al. (2026). TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents. https://aclanthology.org/2026.findings-emnlp.398/
4. Adxamov, D. (2026). A Hybrid Search-Based RAG Approach for a Question-Answering System on Regulatory Documents in Uzbek. https://innovativepublication.uz/index.php/jelsi/article/view/6287
5. Danielyan, T., Avetisyan, M., & Davtyan, H. (2026). Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning. https://aclanthology.org/2026.emnlp-industry.266/
6. Yao, Y. et al. (2026). When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG. https://aclanthology.org/2026.aacl-long.42/
7. Kodirov, Y. ScriptTime-UZ, fixed experiment revision `18475de53716b5d41afe23cea228eabf3206dc1d`. https://github.com/alproger/ScriptTime-UZ/tree/18475de53716b5d41afe23cea228eabf3206dc1d
8. Republic of Uzbekistan. O‘RQ-798 (28 October 2022), Article 5. https://lex.uz/docs/-6257345 ; new Labour Code: https://lex.uz/uz/docs/-6257288
9. Cabinet of Ministers of Uzbekistan. Resolution 214, Annex 3a, clause 3, historical versions: https://lex.uz/uz/docs/-6479366?ONDATE=26.11.2025 and https://lex.uz/uz/docs/-6479366?ONDATE=03.07.2026
10. Cabinet of Ministers of Uzbekistan. Presidential school governance regulation, clause-level amendment notes. https://lex.uz/docs/-4387224
