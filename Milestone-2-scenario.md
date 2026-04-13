# Demo Scenario: April 23rd Festival in Göktürk

> A simulated timeline is used during the demo presentation, where dates are quickly passed through.

---

## Characters

### 1. Zeynep — Organizer / Presenter
- **Profile:** Math Teacher. One of the architects behind the Kovan project.
- **Family:** Married, has a 5-year-old daughter. Highly values neighborhood culture for her daughter's development and socialization.
- **Role:** Creates the event, brings the community together, and demonstrates the application's **Organizer** cycle.

### 2. Ayşe — Participant 1
- **Profile:** Works at an architecture office, has a demanding work schedule. Prone to creative projects and handicrafts.
- **Family:** Has a 6-year-old son.
- **Role:** A social and supportive participant who discovers the event on Kovan and takes on the face painting task.

### 3. Burak — Participant 2
- **Profile:** An entrepreneur working on e-commerce infrastructures and a new lighting brand. Practical, quick to find solutions for logistical issues. His spacious car makes material transport easy.
- **Family:** Has two daughters aged 5 and 7.
- **Role:** The "Problem Solver" participant who provides physical material support (sacks, ropes) for the event.

### 4. Cem — Participant 3 (Edge Case)
- **Profile:** A financial analyst at a corporate company. Tries to spend weekends and holidays with his family.
- **Family:** Has a 4-year-old son.
- **Role:** A user who wants to participate but cannot come due to a last-minute crisis — tests the application's **No-Show** rule.

### 5. Moderator — System Narrator
- **Role:** Facilitates transitions between characters on stage and explains the **State Machine** rules and technical architecture behind Kovan to the jury.

---

## Scene 1: Discovery and Cooperation (İmece)
**Simulation Date: April 15**

**Moderator:** "Today, we are going to an event created by Zeynep to see Kovan's potential in the neighborhood. According to the system status, the event is currently in the **EDITABLE** stage."

**Zeynep:** "My daughter has turned 5, and I want her to experience the joy of the old holidays. I opened the Kovan app and created an April 23rd Festival in Göktürk Özgecan Aslan Park. I set the capacity to 20 children/families. In the description, I wrote: *'We will play street games, we are doing this by imece (cooperation/communal effort).'*"

**Ayşe:** "While browsing the Kovan app, I saw this event within a **500-meter blurred area**. The concept is fantastic! I immediately press the **JOIN** button for my 6-year-old son."

**Burak:** "I also say **JOIN** to participate with my two daughters."

**Cem:** "I also **JOIN** to come with my 4-year-old son."

**Moderator:** "As soon as the participants changed to **JOINED** status, they saw the exact location (Özgecan Aslan Parkı) and were included in the **Group Chat**."

### Group Chat

| | |
|---|---|
| **Ayşe** | "I'll bring the face painting supplies, I can paint the kids' faces!" |
| **Burak** | "Great, I'm coming with my car. I will get the materials for the sack race and tug-of-war from the warehouse and bring them." |
| **Cem** | "We will take care of tea and plastic cups for everyone on our way." |
| **Zeynep** | "Excellent solidarity! See you in the wide grassy area in the middle of the park on Thursday, April 23rd, at 14:00." |

---

## Scene 2: Last 24 Hours and Check-in Window
**Simulation Date: April 22, 14:00**

**Moderator:** "Time has quickly passed. There are exactly 24 hours left until the event. Kovan's most critical mechanism is activated: the **Check-in Window** opens.

> *Why does Kovan have a Check-in status at all?*
>
> Think about it from the organizer's perspective: Zeynep bought materials and arranged the park space for a specific number of families. If half the participants silently drop out on the last day, the event falls apart. The Check-in step — available only in the final 24 hours before the event — forces participants to make a conscious, active confirmation: *'I am definitely coming.'* This transforms a soft RSVP into a binding commitment. It also enables the No-Show tracking system: anyone who checked in but did not appear is automatically flagged by the State Machine, creating accountability and discouraging casual sign-ups that waste organizers' effort. The event is now **locked** — the right to cancel has ended."

**Ayşe:** "I received a notification: *'24 hours left until the event, confirm your participation.'* I open the app and press the Check-in button."
> `JOINED → CHECK-IN`

**Burak:** "I loaded the materials into the car and confirm my participation by Check-in."
> `JOINED → CHECK-IN`

**Cem** *(turning to the group with a sad expression)*: "Guys, I'm writing to the chat group — I'm so sorry. My son got a fever last night, we won't be able to come to the park tomorrow. Happy holidays everyone."

**Zeynep:** "Get well soon, Cem, health comes first."

---

## Scene 3: April 23rd Excitement
**Simulation Date: April 23, 14:00**

**Moderator:** "And Thursday, April 23rd! Göktürk Özgecan Aslan Park is bustling."

**Zeynep:** "Ayşe and Burak arrived at the park with their children. While Ayşe painted the children's faces, we had a fantastic race with the sacks Burak brought. It was a marvelous event thanks to the communal effort."

---

## Scene 4: Closure and No-Show Sanction
**Simulation Date: April 23, 17:00**

**Zeynep:** "The festival is over, everyone is leaving very happy. Now, as the organizer, I log into the application and close the event."

**Zeynep:** "On the closing screen, I mark Ayşe and Burak — who confirmed Check-in and came to the park — as **ATTENDED**. I close the event by leaving Cem, who did not come, blank."

**Moderator:** "The moment Zeynep closes the event, the State Machine works flawlessly:
- Ayşe and Burak's status becomes **COMPLETED** → a **48-hour Evaluation window** instantly opens for them.
- Cem did not attend → status becomes **NO-SHOW** → no evaluation window opens."

---

## Scene 5: Instant Evaluation and Conclusion
**Simulation Date: April 23, 17:05**

**Ayşe:** "Just as we are leaving the park, a notification drops from Kovan: *'Event completed, would you like to evaluate it?'* While the excitement is still fresh, I immediately open the app and evaluate Zeynep as the organizer."

**Moderator:** "Notice the evaluation traits Ayşe sees: **Well-organized, Engaging, Welcoming** on the positive side, and **Disorganized, Boring, Unwelcoming** on the negative side.

> *Why these six specific traits, and not generic stars?*
>
> Kovan uses separate evaluation systems for services and events because they measure fundamentally different things. A one-to-one skill exchange — say, a plumber fixing your sink — deserves traits like Punctual, Helpful, and Kind. But a community event is judged by a completely different standard. Did the organizer make every family feel like they belonged there? That is **Welcoming**. Did the activities hold the children's attention for three hours? That is **Engaging**. Did the schedule, materials, and space come together seamlessly? That is **Well-organized**. These three dimensions map directly onto how Kovan calculates the **Event Hot Score** — which determines how prominently an event surfaces in neighborhood discovery feeds. A well-organized and welcoming organizer earns higher visibility for their future events. The negative counterparts (**Disorganized, Boring, Unwelcoming**) are kept private — only visible to the organizer — so the system incentivizes improvement without public shaming."

**Ayşe:** "I give Zeynep the **'Welcoming'** and **'Well-organized'** traits. And I want to share this memory — I instantly upload the photo of that wonderful moment I captured during the kids' sack race to the review!"

*(Photo upload and review panel appear on screen)*

**Moderator:** "Ayşe can attach up to **3 photos**, each up to **10 MB**.

> *Why exactly 3 images?*
>
> A review is a moment of reflection, not a photo album. Three images are enough to tell the story of an event — the setting, the activity, the people — without turning the review section into a media feed. More than that would push the focus away from the written evaluation and create noise for future readers browsing the organizer's profile. We deliberately kept it constrained so every image shown in a review carries real significance.
>
> *Why 10 MB per image?*
>
> Modern smartphones — especially flagship models common among our target demographic — produce photos between 5 and 8 MB in standard camera quality. Capping at 10 MB means users can upload directly from their camera roll without any compression step. Going lower would frustrate users or silently degrade their photos; going higher would open the door to video files and create unsustainable storage costs. 10 MB is the sweet spot where quality is preserved and the system remains practical."

**Burak:** "I will also use that 48-hour window when I get home tonight and give Zeynep's organizer profile a great review."

---

**Zeynep (Closing Remarks):**

> "Kovan is not just an event finding application — it is a **digital bridge** that brings together families or individuals who live in a neighborhood, have similar lifestyles, and are looking for a reliable community. Thanks to our rules like Check-in and No-Show, planned events do not fall through; and with instant evaluations and shared photos, the neighborhood's digital memory is also created. Thank you for listening."

---

## Turkish version 
1. Zeynep (Organizatör - Sunucu)
Profil: Matematik Öğretmeni. Kovan projesinin arkasındaki mimarlardan biri.
Aile: Evli, 5 yaşında bir kızı var. Kızının gelişimi ve sosyalleşmesi için mahalle kültürünü çok önemsiyor.
Rolü: Etkinliği oluşturan, topluluğu bir araya getiren ve uygulamanın "Organizer" döngüsünü sergileyen kişi.
2. Ayşe (Katılımcı 1)
Profil: Mimarlık ofisinde çalışıyor, yoğun bir iş temposu var. Yaratıcı projelere ve el işlerine yatkın.
Aile: 6 yaşında bir oğlu var.
Rolü: Kovan'da etkinliği keşfedip yüz boyama görevini üstlenen, sosyal ve destekleyici katılımcı.
3. Burak (Katılımcı 2)
Profil: E-ticaret altyapıları ve yeni bir aydınlatma markası üzerine çalışan bir girişimci. Pratik, lojistik konularda hızlı çözüm üreten biri. Arabası geniş olduğu için malzeme taşımak onun için kolay.
Aile: 5 ve 7 yaşlarında iki kızı var.
Rolü: Etkinliğe fiziksel malzeme (çuval, halat) desteği sağlayan "Problem Çözücü" katılımcı.
4. Cem (Katılımcı 3 - Edge Case)
Profil: Kurumsal bir şirkette finans analisti. Hafta sonu ve tatil planlarını ailesiyle geçirmeye çalışıyor.
Aile: 4 yaşında bir oğlu var.
Rolü: Etkinliğe katılmak isteyen ancak son dakika gelişen bir kriz nedeniyle gelemeyen ve uygulamanın "No-Show" kuralını test eden kullanıcı.
5. Moderatör (Sistem Anlatıcı)
Rolü: Sahnede karakterler arası geçişi sağlayan, Kovan'ın arkasında çalışan "State Machine" kurallarını ve teknik mimariyi jüriye anlatan teknik kişi.

### 🎬 Demo Senaryosu: Göktürk'te 23 Nisan Şenliği
(Demo sunumu sırasında tarihlerin üzerinden hızlıca geçildiği, simüle edilmiş bir zaman akışı kullanılır.)

#### Sahne 1: Keşif ve İmece (Simülasyon Tarihi: 15 Nisan)

**Moderatör:** "Bugün Kovan'ın mahalledeki potansiyelini görmek için Zeynep'in oluşturduğu bir etkinliğe gidiyoruz. Sistemdeki duruma göre etkinlik şu an EDITABLE (Düzenlenebilir) aşamasında."

**Zeynep:** "Kızım 5 yaşına geldi ve onun eski bayram coşkusunu yaşamasını istiyorum. Kovan uygulamasını açtım ve Göktürk Özgecan Aslan Parkı'nda bir 23 Nisan Şenliği oluşturdum. Kapasiteyi 20 çocuk olarak belirledim. Açıklamaya da 'Sokak oyunları oynayacağız, imece usulü yapıyoruz' yazdım."

**Ayşe:** "Kovan uygulamasında gezinirken 500 metrelik bulanık (blur) alan içinde bu etkinliği gördüm. Konsept harika! 6 yaşındaki oğlum için hemen JOIN (Katıl) butonuna basıyorum." Burak: "Ben de iki kızımla katılmak için JOIN diyorum." Cem: "4 yaşındaki oğlumla gelmek için ben de JOIN diyerek katılıyorum."

**Moderatör:** "Katılımcılar JOINED statüsüne geçtiği an tam lokasyonu (Özgecan Aslan Parkı) gördüler ve Grup Sohbetine dahil oldular."
Grup Sohbeti Ekranı (Ekrana Yansıtılır):

**Ayşe:** "Ben yüz boyama malzemelerini getiriyorum, çocukların yüzlerini boyayabilirim!"

**Burak:** "Süper, ben de arabayla geliyorum. Çuval yarışı ve halat çekme için malzemeleri depodan alıp getireceğim."

**Cem:** "Biz de gelirken herkes için çay ve plastik bardakları hallederiz."

**Zeynep:** "Mükemmel dayanışma! 23 Nisan Perşembe 14:00'te parkın ortasındaki geniş çim alanda görüşürüz."


#### Sahne 2: Son 24 Saat ve Teyit [Check-in] Penceresi (Simülasyon Tarihi: 22 Nisan, Saat 14:00)

**Moderatör:** "Zaman hızla aktı. Etkinliğe tam 24 saat kaldı. Kovan'ın en kritik mekanizması devreye giriyor: **Check-in Penceresi** açılıyor.

> *Neden Check-in statüsü var?*
>
> Zeynep'in perspektifinden düşünelim: belirli sayıda aile için malzeme aldı, park alanı ayarladı. Son gün katılımcıların yarısı sessizce çekilirse etkinlik yarım kalır. Check-in adımı — yalnızca etkinlikten önceki son 24 saatte aktif olur — katılımcıyı bilinçli ve aktif bir teyit vermeye zorlar: *'Kesinlikle geliyorum.'* Bu sayede yumuşak bir RSVP, bağlayıcı bir taahhüde dönüşür. Check-in aynı zamanda No-Show takip sisteminin temelini oluşturur: teyit verip gelmeyen kişi State Machine tarafından otomatik olarak işaretlenir, bu da sorumsuz kayıtları caydırır ve organizatörlerin emeğini korur. Etkinlik artık **kilitlendi** — iptal hakkı sona erdi."

**Ayşe:** "Telefonuma 'Etkinliğe 24 saat kaldı, katılımınızı teyit edin' bildirimi geldi. Uygulamayı açıp Check-in butonuna basarak kesin geleceğimi onaylıyorum." (Ekranda Ayşe: JOINED -> CHECK-IN olur) Burak: "Ben de malzemeleri arabaya yükledim, Check-in yaparak katılımımı teyit ediyorum." (Ekranda Burak: JOINED -> CHECK-IN olur)

(Cem telefonu elinde üzgün bir ifadeyle gruba döner.)

**Cem:** "Arkadaşlar sohbet grubuna yazıyorum, çok üzgünüm. Oğlum gece ateşlendi, yarın parka gelemeyeceğiz. Herkese iyi bayramlar."

**Zeynep:** "Çok geçmiş olsun Cem, sağlık olsun."

#### Sahne 3: 23 Nisan Coşkusu (Simülasyon Tarihi: 23 Nisan, Saat 14:00)
**Moderatör:** "Ve 23 Nisan Perşembe! Göktürk Özgecan Aslan Parkı cıvıl cıvıl."

**Zeynep:** "Ayşe ve Burak çocuklarıyla parka geldiler. Ayşe çocukların yüzünü boyarken, Burak'ın getirdiği çuvallarla harika bir yarış yaptık. İmece usulüyle muazzam bir etkinlik oldu."

#### Sahne 4: Kapanış ve No-Show Yaptırımı (Simülasyon: 23 Nisan, Saat 17:00)

**Zeynep:** "Şenlik bitti, herkes çok keyifli ayrılıyor. Şimdi organizatör olarak uygulamaya giriyorum ve etkinliği sonlandırıyorum." (Zeynep telefondan işlem yapar)

**Zeynep:** "Kapanış ekranında Check-in teyidini vermiş ve parka gelmiş olan Ayşe ve Burak'ı ATTENDED (Katıldı) olarak işaretliyorum. Gelemeyen Cem'i ise boş bırakarak etkinliği kapatıyorum (Close Event)."

**Moderatör:** "Zeynep etkinliği kapattığı an State Machine kusursuz işler. Ayşe ve Burak'ın durumu COMPLETED olur ve onlar için 48 saat sürecek olan Evaluation (Değerlendirme) penceresi anında açılır. Cem katılmadığı için açılmaz."

#### Sahne 5: Anında Değerlendirme ve Kapanış (Simülasyon: 23 Nisan, Saat 17:05)

**Ayşe:** "Biz tam parktan ayrılırken telefonuma Kovan'dan bildirim düşüyor: 'Etkinlik tamamlandı, değerlendirmek ister misiniz?' Coşku hala tazeyken hemen uygulamayı açıyorum ve Zeynep'i değerlendiriyorum."

**Moderatör:** "Ayşe'nin gördüğü değerlendirme seçeneklerine dikkat edin: pozitif tarafta **İyi Organize Edilmiş, Sürükleyici, Kucaklayıcı**; negatif tarafta **Dağınık, Sıkıcı, Dışlayıcı**.

> *Neden bu altı özel trait, jenerik yıldızlar değil?*
>
> Kovan, hizmetler ve etkinlikler için ayrı değerlendirme sistemleri kullanır çünkü bunlar temelden farklı şeyleri ölçer. Bire bir beceri alışverişi — örneğin tesisatçının musluğunuzu tamir etmesi — Dakik, Yardımsever, Nazik gibi traitler gerektirir. Ancak bir topluluk etkinliği tamamen farklı bir standartla yargılanır. Organizatör her aileyi ait hissettirebildi mi? Bu **Kucaklayıcı**'dır. Etkinlikler çocukların dikkatini üç saat boyunca tutabildi mi? Bu **Sürükleyici**'dir. Program, malzemeler ve alan kusursuz bir araya geldi mi? Bu **İyi Organize Edilmiş**'tir. Bu üç boyut, Kovan'ın **Etkinlik Sıcaklık Puanı**'nı — bir etkinliğin mahalle keşif akışında ne kadar öne çıkacağını belirleyen skoru — doğrudan etkiler. Negatif karşılıklar (**Dağınık, Sıkıcı, Dışlayıcı**) gizli tutulur — yalnızca organizatör görebilir — böylece sistem kamuoyu önünde utandırmadan iyileştirmeyi teşvik eder."

**Ayşe:** "Zeynep'e **'Kucaklayıcı'** ve **'İyi Organize Edilmiş'** traitlerini veriyorum. Ve bu anı paylaşmak istiyorum — çocukların çuval yarışı yaparken çektiğim o harika anın fotoğrafını sıcağı sıcağına değerlendirmeme yüklüyorum!"

*(Ekranda anında fotoğraf yükleme ve review paneli görünür)*

**Moderatör:** "Ayşe en fazla **3 fotoğraf** ekleyebilir, her biri en fazla **10 MB**.

> *Neden tam olarak 3 fotoğraf?*
>
> Bir değerlendirme anlık bir düşüncedir, fotoğraf albümü değil. Üç fotoğraf bir etkinliğin hikayesini anlatmak için yeterlidir — mekan, etkinlik, insanlar. Daha fazlası, odağı yazılı değerlendirmeden uzaklaştırır ve organizatörün profiline göz atan kullanıcılar için gürültü yaratır. Her görüntünün gerçek bir anlam taşıması için sınırı bilinçli olarak düşük tuttuk.
>
> *Neden 10 MB?*
>
> Modern akıllı telefonlar — özellikle hedef demografimizde yaygın olan amiral gemisi modeller — standart kamera kalitesinde 5 ile 8 MB arasında fotoğraf üretir. 10 MB sınırı, kullanıcıların fotoğraf galerisinden doğrudan herhangi bir sıkıştırma adımı olmadan yükleyebileceği anlamına gelir. Daha düşük bir limit kullanıcıları hayal kırıklığına uğratır veya fotoğraflarını sessizce bozar; daha yüksek bir limit video dosyalarına kapı aralar ve sürdürülemez depolama maliyetleri yaratır. 10 MB, kalitenin korunduğu ve sistemin pratik kaldığı ideal noktadır."

**Burak:** "Ben de akşam eve geçince o 48 saatlik pencereyi kullanıp Zeynep'in organizatör profiline harika bir değerlendirme yapacağım."

**Zeynep (Kapanış Sözü):** "Kovan, sadece bir etkinlik bulma uygulaması değil; Bir mahallede yaşayan, benzer yaşam biçimlerine sahip ve güvenilir bir topluluk arayan aileleri veya kişileri bir araya getiren dijital bir köprüdür. Check-in ve No-Show gibi kurallarımız sayesinde planlanan etkinlikler yarı yolda kalmıyor; anında yapılan değerlendirmeler ve paylaşılan fotoğraflarla da mahallenin dijital hafızası oluşuyor. Bizi dinlediğiniz için teşekkür ederiz."
