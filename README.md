<p align="center">
  <img src="logo.png" alt="SimMérnök logó" width="140">
</p>

# SimMérnök

A SimMérnök egy magyar nyelvű, autóverseny-szimulátorokhoz fejlesztett, mesterséges intelligenciával támogatott virtuális versenymérnök és spotter alkalmazás, amelynek célja, hogy még valósághűbbé és élvezetesebbé tegye a szimulátoros versenyzést.

Támogatott szimulátorok:

- **iRacing**
- További szimulátorok fejlesztés alatt

A SimMérnök a verseny alatt rádión beszél hozzád: spotterként jelzi a melletted haladó autókat, a zászlókat és a veszélyes helyzeteket, mérnökként pedig az üzemanyagról, a stratégiáról, a gumikról, a köridőkről és az ellenfelekről. Push-to-Talk gombbal kérdezhetsz is tőle.

## Főbb funkciók

- **Spotter:** melletted haladó autók, zászlók, lassú vagy álló autók, balesetek jelzése.
- **Versenymérnök:** üzemanyag- és boxstratégia, gumiállapot, köridők, szektoridők, az ellenfelekhez mért különbségek és biztatás.
- **Push-to-Talk:** kérdezhetsz a mérnöktől a verseny közben.
- **Autóbeállítás-javaslatok:** a program a pályához, az autóhoz és az aktuális körülményekhez illő beállításokat is javasol automatikusan, három változatban (agresszív, közepes, biztonsági), és a session elején megmondja, száraz vagy esőgumi kell-e.
- **Memória:** a program megjegyzi a korábbi adatokat – időeredményeket, fogyasztást, boxidőket, beállításokat –, így az AI ezek ismeretében tud tanácsot adni.

## Letöltés

A legfrissebb verzió a **[Releases](../../releases/latest)** oldalon érhető el: töltsd le a `SimMernok.exe` fájlt, és indítsd el. Telepítés nem szükséges.

A kiadás mellett található `SimMernok.exe.sha256` fájlt nem kell letölteni: ezzel a program automatikus frissítője ellenőrzi, hogy a letöltött új verzió hibátlan-e.

## Követelmények

- Windows 10 vagy 11 (64 bites)
- iRacing (jelenleg ez a támogatott szimulátor)
- Saját **OpenAI API-kulcs** – lásd lent
- Mikrofon a Push-to-Talk kérdésekhez – lásd lent

### Mikrofon

Az AI-jal való rádiókommunikációhoz **külön mikrofon** használata javasolt. Bluetooth fül- és fejhallgatóknál nem garantált, hogy a készülék egyszerre tudja kezelni a hang lejátszását és a mikrofon felvételét: ilyenkor a hangminőség romolhat, vagy a felvétel akadozhat.

## OpenAI API-kulcs

### Miért kell?

A SimMérnök mérnöki üzeneteit, a hangját és a Push-to-Talk kérdések megértését az OpenAI mesterséges intelligenciája adja. A program ehhez a **saját API-kulcsodat** használja: az AI-szolgáltatást közvetlenül te veszed igénybe az OpenAI-tól, a programon keresztül.

**API-kulcs (és feltöltött OpenAI-egyenleg) nélkül csak az előre felvett spotter-hangok működnek** (pl. „Autó balról!”, zászlók). A mérnök beszéde, a stratégiai tanácsok, az autóbeállítás-javaslatok és a Push-to-Talk kérdezés ilyenkor nem érhetők el.

### Hogyan működik, mennyibe kerül?

- Az API használata **felhasználás alapján fizetős**: annyit fizetsz, amennyit a program ténylegesen használ. Ez **nem azonos a ChatGPT-előfizetéssel** – a ChatGPT Plus nem tartalmaz API-keretet.
- **Tájékoztató költség:** átlagosan heti 6 óra játékkal, normál beállításokon a havi költség az **Általános** oldalon választott hangmodelltől függ:
  - **Új kis modell** (alapbeállítás): kb. havi **2–3 dollár** 40 óra játékkal számolva
  - **Új nagy modell** (szebb kiejtés): kb. havi **6–10 dollár** 40 óra játékkal számolva

  Ezek becsült összegek, a tényleges költség a használattól függ: a sok egyedi kérdés és válasz (Push-to-Talk) növeli.
- Az egyenleget előre töltöd fel az OpenAI-fiókodban; a díjat az OpenAI vonja le, a SimMérnök nem kezel pénzt.
- Javasolt **havi költségkeretet** beállítani (Limits / Usage limits), így biztosan nem lépheted túl a szándékolt összeget.

> **⚠️ Fontos:** az OpenAI API-t mindenki a saját felelősségére használja. Az említett költségek csak becsült értékek, a tényleges költség ezeknél sokkal több, de kevesebb is lehet. Mindig figyelj oda a költségeidre, és állíts be költési limitet az OpenAI-fiókodban!
>
> Javasolt az OpenAI-fiókban havi költségkeretet, költségfigyelmeztetést és – amennyiben elérhető – tényleges költési korlátot beállítani. A költségfigyelmeztetések önmagukban nem akadályozzák meg a további API-hívásokat, és a költési korlát érvényesítése is késhet. A felhasználó felelőssége az API-használat és a kapcsolódó költségek rendszeres ellenőrzése.

### Hogyan készítsd el?

1. Lépj be vagy regisztrálj a **[platform.openai.com](https://platform.openai.com)** oldalon.
2. A **Billing** menüben adj meg fizetési módot, és tölts fel egyenleget.
3. Az **API keys** menüben kattints a **Create new secret key** gombra. Lejáratnál érdemes hosszabb időt vagy lejárat nélküli kulcsot választani – lejárt kulccsal a program nem tud kapcsolódni.
4. **Másold ki a kulcsot** – csak egyszer jelenik meg.
5. A SimMérnökben az **Általános** oldalon illeszd be az **API kulcs** mezőbe, és kattints a **Mentés** gombra. Ha minden rendben, az *AI kapcsolat* állapota **Csatlakoztatva** lesz.

### Biztonság

- A kulcsot a program **titkosítva, csak a saját gépeden** tárolja (a Windows beépített adatvédelmével); csak a te Windows-felhasználód tudja visszafejteni.
- A kulcs kizárólag az OpenAI felé megy, más szervernek a program nem küldi el.
- A kulcsot ne oszd meg senkivel. Ha mégis kikerülne, a platform.openai.com oldalon egy kattintással visszavonhatod, és újat készíthetsz.

## Első indítás

A program nincs digitálisan aláírva, ezért a Windows első indításkor figyelmeztethet („A Windows megvédte a számítógépet”). Ilyenkor kattints a **További információ**, majd a **Futtatás mindenképp** gombra.

## Frissítések

A program indításkor és futás közben ellenőrzi, van-e új verzió. Ha van, a frissítés kötelező: egy kattintással letölti és újraindul. Frissítés nélkül a szimulátor-kapcsolat és az AI-mérnök nem működik.
A fejlesztéssel kapcsolatos további információk, segítség kérés a program Discord csatornáján elérhetők: https://discord.gg/XKZnbdumE

## Fontos tudnivalók

- **A szimulátort nem módosítja.** A SimMérnök kizárólag olvassa a szimulátor által a külső programok számára elérhetővé tett telemetria-adatokat. A játék fájljaihoz, beállításaihoz és működéséhez nem nyúl, és semmilyen módon nem avatkozik bele a versenybe.
- **Neveket nem használ.** A program sem a rádióüzenetekben, sem a mesterséges intelligencia felé küldött adatokban nem használja más versenyzők, így az ellenfelek nevét sem. Az ellenfeleket kizárólag a helyezésük vagy az autójuk alapján azonosítja.
- **Mesterséges intelligencia által generált hang.** A versenymérnök és a spotter hangját mesterséges intelligencia állítja elő; a rádióban hallható hang nem egy valódi személy hangja.
- **Folyamatos fejlesztés.** A SimMérnök jelenleg is aktív fejlesztés alatt áll. Emiatt előfordulhat, hogy egyes funkciók egy-egy frissítés után átmenetileg nem, vagy a korábbitól eltérően működnek, és nem garantálható, hogy minden funkció a jövőben is változatlan formában elérhető marad. A felmerülő hibákat a következő frissítések igyekeznek mielőbb javítani.

## Adatkezelés

Az AI-funkciókhoz a program a verseny adatait (pl. köridők, helyezések, üzemanyag, ellenfelek iRatingje – nevek nélkül) és a Push-to-Talk hangfelvételt az OpenAI-nak küldi el feldolgozásra, a saját API-kulcsoddal. Más szolgáltatásnak adatot nem továbbít.

## Felhasznált külső komponensek

A program a következő nyílt forráskódú NuGet-csomagokat használja:

| Csomag | Verzió | Mire használja | Licenc |
|---|---|---|---|
| [NAudio](https://github.com/naudio/NAudio) | 2.4.0 | hanglejátszás, mikrofonfelvétel (Push-to-Talk), rádióeffekt | MIT |
| [SharpDX.DirectInput](https://github.com/sharpdx/SharpDX) | 4.2.0 | kormány- és gombdoboz-gombok olvasása (PTT, némítás) | MIT |
| [YamlDotNet](https://github.com/aaubry/YamlDotNet) | 16.3.0 | a szimulátor session-adatainak beolvasása | MIT |

A `SimMernok.exe` tartalmazza a [.NET 8](https://github.com/dotnet/runtime) futtatókörnyezetet is (MIT licenc), ezért nem kell külön telepíteni. A szimulátor telemetriáját a program saját kóddal olvassa.

A komponensek licencének teljes szövege a [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) fájlban található.

## Jogi nyilatkozat

A SimMérnök független program, nem áll kapcsolatban az említett szimulátorok fejlesztőivel (pl. iRacing.com Motorsport Simulations LLC), és azok nem támogatják. A szimulátorok nevei a jogtulajdonosaikéi. A program „ahogy van” alapon, garancia nélkül érhető el.

## Felelősségkorlátozó nyilatkozat

A szoftver jelenlegi állapotában („AS IS”), kifejezett vagy hallgatólagos garanciák nélkül kerül rendelkezésre bocsátásra.

A felhasználó a szoftvert saját felelősségére használja. A fejlesztő nem garantálja a program hibamentes működését, folyamatos elérhetőségét, illetve a szolgáltatott információk és mesterséges intelligencia által generált javaslatok pontosságát.

A fejlesztő az alkalmazandó jogszabályok által megengedett mértékben nem vállal felelősséget a program használatából eredő károkért, adatvesztésért, versenyeredményekért vagy harmadik fél szolgáltatásainak használatából eredő költségekért.

A mesterséges intelligencia által generált információk, stratégiai és autóbeállítási javaslatok pontatlanok vagy hibásak lehetnek. A felhasználó saját belátása szerint dönt azok alkalmazásáról.

A SimMérnök kizárólag szimulátoros használatra készült, valós gépjárművek vezetéséhez, versenyzéshez vagy biztonságkritikus döntések meghozatalához nem használható.

A fejlesztő nem garantálja a külső szolgáltatások és szimulátorok jövőbeli kompatibilitását, elérhetőségét, változatlan működését vagy árazását.

A jelen nyilatkozat nem korlátozza azokat a jogokat és felelősségi kötelezettségeket, amelyek az alkalmazandó jogszabályok alapján nem zárhatók ki.
