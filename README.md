# 📺 StreamWars Tycoon

**Satirični striming tajkun – moderni rimejk kultne igre Mad TV (1991).**

Umjesto TV stanice iz 90-ih, preuzimaš ulogu direktora malog, tek osnovanog striming servisa u ogromnoj poslovnoj zgradi *Stream Tower*. Krećeš se liftom između spratova, kupuješ licence, snimaš originalne serije, igraš se algoritmom, sabotiraš konkurenciju i pokušavaš da održiš naklonost harizmatične investitorke Valentine.

Igra je jedan samostalan `index.html` fajl – bez build koraka i bez zavisnosti.

---

## ▶️ Pokretanje

```bash
git clone https://github.com/bojandjokic/streamwars-tycoon.git
cd streamwars-tycoon
# otvori index.html u pregledaču, ili:
python3 -m http.server 8000   # pa http://localhost:8000
```

Radi u svakom modernom pregledaču (Chrome, Firefox, Edge, Safari). Igra se automatski čuva u `localStorage` na kraju svakog dana.

---

## 🏢 Zgrada

| Sprat | Lijevo | Desno |
|---|---|---|
| 6 · Serveri | 🖥️ Serverska farma – kapacitet i sajber zaštita | ✂️ Odjel za otkazivanje – obnovi ili otkaži sezonu |
| 5 · Uprava | 💼 Tvoja kancelarija – preporuke, izlazak, cijena, statistika | 💎 Valentina – investitorka |
| 4 · Studio | 🎬 Studio – snimanje originala | ☕ Kantina – tračevi |
| 3 · Berza | 🎞️ Berza sadržaja – licence | ⚖️ Pravnik Mile – produženje licenci |
| 2 · Marketing i IT | 📣 Marketing – trejleri, influenseri, kontroverze | 🕶️ Žarko · „IT usluge” – sabotaža |
| 1 · Konkurencija | 🦖 Streamzilla | 🕳️ WatchHole+ |
| 0 · Lobi | 🎁 Poklon šop | 📰 Recepcija – uputstvo i vijesti |

Klikni na vrata – lik sam dolazi do lifta, vozi se na sprat i ulazi u prostoriju. Sat teče dok hodaš (dan traje 08:00–20:00), zaustavlja se u prostorijama, ali svaka akcija troši vrijeme. Brzina ▶ / ▶▶ / ▶▶▶.

---

## 🎮 Mehanike

### Sadržaj i algoritam
- **Licence** sa berze važe ograničen broj dana; konkurenti kupuju sa iste berze.
- **3 preporuke sedmice** određuju koliko pretplatnika privlačiš: `kvalitet × svježina × trend žanra × hajp`.
- **Trendovi žanrova** mijenjaju se svakog ponedjeljka.
- **Izlazak originala:** *bindž* (sve epizode odjednom – veliki skok pa „bindž-mamurluk”) ili *epizoda po epizoda* (stabilno zadržavanje).
- **Cijena pretplate** (5,99–19,99 €) balansira prihod i odliv.

### 🎬 Snimanje (Studio, 7 koraka)
1. **Koncept** – žanr, film/serija, produkcijske vrijednosti
2. **Ekipa** – režiser, scenarista, glavni glumac (gluma, zvjezdani hajp, uklapanje u žanr)
3. **Lokacija** – 9 lokacija, od seoske kafane do svemirskog broda
4. **Scene** – scenario od 5–6 scena; uvod traži „udicu”, kraj vrhunac; raznovrsnost se nagrađuje
5. **Rekviziti** – do 3; kič rekviziti vole komediju i rijaliti
6. **Muzika i post** – 8 vrsta muzike, specijalni efekti, stil montaže
7. **Pregled** i „Klapa!”

Bočni panel prikazuje **procjenu kritičara** (A–F po 9 komponenti), očekivani kvalitet, budžet i trajanje.
**9 tajnih kombinacija** (npr. *Kultni horor*, *Toliko loše da je dobro*, *Kafanski noar*) daje +10/+12 kvaliteta i hajp.
Tokom snimanja iskaču **problemi na setu** sa dva izbora koji mijenjaju kvalitet, rokove ili budžet.

### 📣 Marketing i 🕶️ prljavi trikovi
- Trejler, influenseri (rizik skandala), vještačka kontroverza (rizik po ugled), ručak sa kritičarem, bot farma.
- Sabotaža konkurencije: DDoS na premijeru, potkupljivanje kritičara, preotimanje glavnog glumca. Ako te uhvate – kazna, pad ugleda i osveta.
- Konkurenti (AI) kupuju licence, snimaju originale i sabotiraju tebe.

### ☎️ Telefon u kancelariji
Tokom dana telefon zvoni (zvuk + treptanje u HUD-u i na 5. spratu). Imaš oko 100 minuta igre da stigneš do kancelarije, inače poziv propada. 12 vrsta poziva: agentica glumca sa popustom, sponzor sa product placementom, novinar, Valentina zove na večeru, distributer sa ekskluzivnom licencom, ucjena bivšeg stažiste, festival, Žarkove dojave, banka sa kreditom, Rexova „ponuda”, potkupljivi kritičar i pogrešan broj za picu.

### 🖥️ Serveri
Premijere opterećuju servere +35%. Ako kapacitet ne izdrži – serveri padaju, pretplatnici bježe.

### ✂️ Satira otkazivanja
Kada sezona završi, algoritam „preporučuje” otkazivanje. Obnoviš li hit – fanovi su u šoku; otkažeš li ga – peticija od 2 miliona potpisa koju niko ne čita.

### 💎 Valentina (omaž Beti iz Mad TV-a)
- Poklone kupuješ u lobiju i lično ih predaješ; ima omiljene i omražene poklone (tračevi u Kantini).
- Postavlja **hirove** sa rokom (poklon, žanr na #1 preporuci, broj pretplatnika, novi original).
- Daje **hitne investicije** i može te jednom u 20 dana spasiti bankrota ako te dovoljno voli.

---

## 🎨 Ilustracije, animacije i zvuk
- Svaka od 14 prostorija ima svoju SVG ilustraciju sa animiranim likom (treptanje, govor, gestikulacija) i animiranim detaljima: para iz aparata za kafu, LED lampice servera, škare koje režu, ticker berze, srca oko Valentine, telefon koji se trese kad zvoni.
- Likovi su crtani u istom **toon stilu kao u igri Odred Senka**: zaobljeni dijelovi tijela (kapsule, sfere, zaobljeni kvadri), velika okrugla glava, oči kao tamni ovali sa bijelim odsjajem, obrve, uši i nos, sjenčenje u stepenicama (svijetlo, osnovna boja, sjena, hladni rub) i tamni obrisi oko svakog dijela. Kretanje je glatko, bez pikselizacije.
- Detalji: sako sa reverima, košulja i kravata, dugmad, radne jakne sa opasačem, džepovima i rajsferšlusom, haljine sa naborima i pojasom, čizme i cipele, frizure (kratka, duga, zalizana, ćelava, kapa, beretka, marama, kapuljača, slušalice), brkovi, naočare, cigara sa dimom.
- Svako ima svoje radnje u mirovanju: Rex puši cigaru, Valentina pravi selfi, Klara priča na telefon, domar Pero briše pod, kurir nosi paket i gleda na sat, a tvoj direktor nosi aktovku, gleda na sat, proteže se i tapka nogom dok čeka lift.
- Kad prođeš pored nekoga, mahne ti i pozdravi te.
- U ilustracijama prostorija likovi su isti toon likovi u većem formatu, smješteni između pozadine i namještaja (stoje iza pulta i stola);  podižu obrve, šetaju pogledom, dišu i rade nešto svoje: recepcionerka i Žarko kucaju, Valentina pijucka šampanjac, režiser viče u megafon, pravnik Mile i Rex pokazuju prstom, kuvarica Rada sipa kafu.
- Muzika: proceduralni chiptune (Web Audio API) sa dvije melodije, sporija noćna varijanta poslije 18:00.
- Zvučni efekti: koraci, lift, vrata, kasa, greška, telefon, klapa, jutarnji džingl, pobjeda i bankrot.
- Dugmad 🎵 i 🔊 u HUD-u uključuju i isključuju muziku i efekte (pamti se u pregledaču).

## 🏆 Cilj
**600.000 pretplatnika i prvo mjesto na tržištu.**
Gubiš ako dug pređe 150.000 €, a Valentina ne priskoči.

---

## 🛠️ Tehnički
- Čist HTML5 + Canvas 2D + vanilla JavaScript, sve u `index.html`
- Fontovi: Baloo 2 i Nunito (Google Fonts)
- Stanje igre: `localStorage` ključ `swt_save`, audio podešavanja `swt_audio`
- Zvuk: Web Audio API, bez audio fajlova
- Ilustracije: inline SVG + CSS animacije (isključene uz `prefers-reduced-motion`)

## 🗺️ Ideje za dalje
- Susreti sa rivalskim direktorima u hodnicima (kao u originalu)
- Više rivala i tržišta po regionima
