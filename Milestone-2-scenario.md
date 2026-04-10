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

**Moderator:** "Time has quickly passed. There are exactly 24 hours left until the event. Kovan's most critical mechanism is activated. The event is **locked**. The right to cancel has ended, and the **CHECK-IN** window has opened for participants to give their 'Definitely Coming' confirmation."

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

**Ayşe:** "Just as we are leaving the park, a notification drops from Kovan: *'Event completed, would you like to evaluate it?'* While the excitement is still fresh, I immediately open the app. I give Zeynep the **'Excellent Communication'** trait. I also instantly upload the photo of that wonderful moment I captured during the kids' sack race to the event's gallery!"
> *(Photo upload and review panel appear on screen)*

**Burak:** "I will also use that 48-hour window when I get home tonight and give Zeynep's organizer profile 5 stars."

---

**Zeynep (Closing Remarks):**

> "Kovan is not just an event finding application — it is a **digital bridge** that brings together families or individuals who live in a neighborhood, have similar lifestyles, and are looking for a reliable community. Thanks to our rules like Check-in and No-Show, planned events do not fall through; and with instant evaluations and shared photos, the neighborhood's digital memory is also created. Thank you for listening."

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

**Moderatör:** "Zaman hızla aktı. Etkinliğe tam 24 saat kaldı. Kovan sisteminin en kritik mekanizması devreye giriyor. Etkinlik kilitlendi. İptal hakkı sona erdi ve katılımcıların 'Kesin Geliyorum' teyidini vermeleri için CHECK-IN penceresi açıldı."

**Ayşe:** "Telefonuma 'Etkinliğe 24 saat kaldı, katılımınızı teyit edin' bildirimi geldi. Uygulamayı açıp Check-in butonuna basarak kesin geleceğimi onaylıyorum." (Ekranda Ayşe: JOINED -> CHECK-IN olur) Burak: "Ben de malzemeleri arabaya yükledim, Check-in yaparak katılımımı teyit ediyorum." (Ekranda Burak: JOINED -> CHECK-IN olur)

(Cem telefonu elinde üzgün bir ifadeyle gruba döner.)

**Cem:** "Arkadaşlar sohbet grubuna yazıyorum, çok üzgünüm. Oğlum gece ateşlendi, yarın parka gelemeyeceğiz. Herkese iyi bayramlar." 

**Zeynep:** "Çok geçmiş olsun Cem, sağlık olsun."
Sahne 3: 23 Nisan Coşkusu (Simülasyon Tarihi: 23 Nisan, Saat 14:00)
Moderatör: "Ve 23 Nisan Perşembe! Göktürk Özgecan Aslan Parkı cıvıl cıvıl."

**Zeynep:** "Ayşe ve Burak çocuklarıyla parka geldiler. Ayşe çocukların yüzünü boyarken, Burak'ın getirdiği çuvallarla harika bir yarış yaptık. İmece usulüyle muazzam bir etkinlik oldu."

#### Sahne 4: Kapanış ve No-Show Yaptırımı (Simülasyon: 23 Nisan, Saat 17:00)

**Zeynep:** "Şenlik bitti, herkes çok keyifli ayrılıyor. Şimdi organizatör olarak uygulamaya giriyorum ve etkinliği sonlandırıyorum." (Zeynep telefondan işlem yapar)

**Zeynep:** "Kapanış ekranında Check-in teyidini vermiş ve parka gelmiş olan Ayşe ve Burak'ı ATTENDED (Katıldı) olarak işaretliyorum. Gelemeyen Cem'i ise boş bırakarak etkinliği kapatıyorum (Close Event)."
Moderatör: "Zeynep etkinliği kapattığı an State Machine kusursuz işler. Ayşe ve Burak'ın durumu COMPLETED olur ve onlar için 48 saat sürecek olan Evaluation (Değerlendirme) penceresi anında açılır.Cem katılmadığı için açılmaz"

#### Sahne 5: Anında Değerlendirme ve Kapanış (Simülasyon: 23 Nisan, Saat 17:05)

**Ayşe:** "Biz tam parktan ayrılırken telefonuma Kovan'dan bildirim düşüyor: 'Etkinlik tamamlandı, değerlendirmek ister misiniz?' Coşku hala tazeyken hemen uygulamayı açıyorum. Zeynep'e 'Mükemmel İletişim' etiketi (trait) veriyorum. Ayrıca az önce çocukların çuval yarışı yaparken çektiğim o harika anın fotoğrafını sıcağı sıcağına etkinliğin galerisine yüklüyorum!" (Ekranda anında fotoğraf yükleme ve review paneli görünür).

**Burak:** "Ben de akşam eve geçince o 48 saatlik pencereyi kullanıp Zeynep'in organizatör profiline 5 yıldız vereceğim."

**Zeynep (Kapanış Sözü):** "Kovan, sadece bir etkinlik bulma uygulaması değil; Bir mahallede yaşayan, benzer yaşam biçimlerine sahip ve güvenilir bir topluluk arayan aileleri veya kişileri bir araya getiren dijital bir köprüdür. Check-in ve No-Show gibi kurallarımız sayesinde planlanan etkinlikler yarı yolda kalmıyor; anında yapılan değerlendirmeler ve paylaşılan fotoğraflarla da mahallenin dijital hafızası oluşuyor. Bizi dinlediğiniz için teşekkür ederiz."

