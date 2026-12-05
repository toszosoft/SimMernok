# SimMérnök

Magyar nyelvű AI versenymérnök és spotter autóverseny szimulátorokhoz.
Szimulátorok:
- **iRacing**
- Le mans Ultimate (fejlesztés alatt)
- Assetto Corsa Competizione (fejlesztés alatt)

A SimMérnök a verseny alatt rádión beszél hozzád: spotterként jelzi a melletted haladó autókat, a zászlókat és a veszélyes helyzeteket, mérnökként pedig az üzemanyagról, a stratégiáról, a gumikról, a köridőkről és az ellenfelekről. Push-to-Talk gombbal kérdezhetsz is tőle.

## Letöltés

A legfrissebb verzió a **[Releases](../../releases/latest)** oldalon érhető el: töltsd le a `SimMernok.exe` fájlt, és indítsd el. Telepítés nem szükséges.

## Követelmények

- Windows 10 vagy 11 (64 bites)
- iRacing
- Saját **OpenAI API-kulcs** (platform.openai.com) – a program az AI-mérnökhöz és a hanghoz használja; a kulcsot titkosítva, csak a saját gépeden tárolja

## Első indítás

A program nincs digitálisan aláírva, ezért a Windows első indításkor figyelmeztethet („A Windows megvédte a számítógépet”). Ilyenkor kattints a **További információ**, majd a **Futtatás mindenképp** gombra.

## Frissítések

A program indításkor és futás közben ellenőrzi, van-e új verzió. Ha van, a frissítés kötelező: egy kattintással letölti és újraindul. Frissítés nélkül az iRacing-kapcsolat és az AI-mérnök nem működik.

## Adatkezelés

Az AI-funkciókhoz a program a verseny adatait (pl. köridők, helyezések, üzemanyag, ellenfelek iRatingje – nevek nélkül) és a Push-to-Talk hangfelvételt az OpenAI-nak küldi el feldolgozásra, a saját API-kulcsoddal. Más szolgáltatásnak adatot nem továbbít.

## Jogi nyilatkozat

A SimMérnök független program, nem áll kapcsolatban az iRacing.com Motorsport Simulations LLC-vel, és nem támogatja azt. Az iRacing név a jogtulajdonosáé. A program „ahogy van” alapon, garancia nélkül érhető el.
