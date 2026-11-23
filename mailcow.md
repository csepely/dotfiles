# Mailcow Dockerized – vállalati GitLab-integráció

## 1. Cél és hatókör

A [Mailcow Dockerized](https://github.com/mailcow/mailcow-dockerized) projekt vállalati GitLab-repozitóriumból legyen telepíthető, konfigurálható és frissíthető, anélkül hogy a futtatási és frissítési folyamat az eredeti GitHub-repozitóriumot feltételezné elsődleges Git-forrásként.

A vállalati repository fork jellegű: őrizze meg az upstream teljes Git-történetét és tagjeit. A vállalati módosítások legyenek minimálisak, elkülöníthetők és könnyen integrálhatók a későbbi upstream változásokkal.

**Első fázis:** kizárólag a Git-forrásfüggőségek megszüntetése és a megoldás lokális tesztelése. Ne változtass a Mailcow szolgáltatásain, a Docker Compose image-hivatkozásain vagy a Docker registry használatán.

**Második fázis:** csak külön elemzés és javaslat a vállalati Artifactory Docker registry használatára, megvalósítás nélkül.

## 2. Felderítés

Vizsgáld meg a teljes repositoryt, különös tekintettel a `generate_config.sh`, `create_cold_standby.sh` és `update.sh` scriptekre, de ne feltételezd, hogy csak ezek érintettek.

Azonosítsd és dokumentáld fájl- és sorhivatkozással:
- a GitHub-specifikus, működést befolyásoló URL-eket és letöltéseket;
- a Git remote-okat létrehozó, átállító vagy feltételező kódot;
- a `fetch`, `pull`, `checkout`, `switch`, `reset`, `clean` és egyéb potenciálisan destruktív műveleteket;
- a beégetett branch-, tag- és repository-feltételezéseket;
- azokat a lépéseket, amelyek vállalati módosításokat írhatnak felül.

Különítsd el a valódi működési függőségeket a dokumentációs hivatkozásoktól. Ne távolíts el minden upstream GitHub-hivatkozást automatikusan.

## 3. Megvalósítási követelmények

1. A telepített példány elsődleges Git-forrása a vállalati GitLab legyen.
2. A scriptek ne állítsák vissza észrevétlenül az upstream GitHub remote-ot, és ne írják felül a vállalati brancheket vagy módosításokat.
3. A Git-történet és az upstream tagek megmaradjanak; az upstream integráció kontrollált, ellenőrizhető folyamat legyen.
4. Válaszd a legkisebb, jól karbantartható, upstream-kompatibilis módosítást. Ha a remote-konfiguráció önmagában elegendő, ne refaktorálj szükségtelenül.
5. Kerüld a beégetett vállalati URL-eket, ahol konfigurálható megoldás megfelelő.
6. Ne vezess be automatikus, jóváhagyás nélküli upstream merge-et.
7. A frissítés hibázzon egyértelműen, ha nem tudja biztonságosan megőrizni a helyi állapotot.

## 4. VM nélküli, automatizált lokális tesztek

Készíts a repositoryban egyetlen paranccsal futtatható regressziós tesztkészletet. Az első körös tesztelés **ne igényeljen VM-et, futó Mailcow-példányt, Docker daemont, root jogosultságot vagy hálózatot**.

### Statikus ellenőrzés
- `bash -n` minden módosított Bash scriptre;
- ShellCheck, ha rendelkezésre áll (hiányát egyértelműen jelezd);
- GitHub-specifikus működési függőségek és veszélyes Git-parancsok célzott felülvizsgálata.

### Valódi Git-műveleteken alapuló szimuláció
Hozz létre ideiglenes, izolált lokális Git-repozitóriumokat az upstream, a vállalati GitLab és a telepített munkakönyvtár szerepére. A Git-műveletek ténylegesen fussanak ezeken a repositorykon; csak a külső szolgáltatásokat és veszélyes rendszerfüggő műveleteket mockold.

Teszteld:
1. Friss klón és konfigurációgenerálási logika vállalati Git-forrással.
2. Frissítés új, vállalati repositoryban elérhető commitra.
3. Vállalati commitok és helyi módosítások megőrzése.
4. Eltérő remote- és branchnevek kezelése.
5. Elérhetetlen remote és hibás frissítés biztonságos kezelése.
6. Merge-konfliktus felismerése, nem destruktív hibakezelés.
7. Nem történik váratlan GitHubra átállítás vagy destruktív reset.
8. Az upstream későbbi változásainak kontrollált integrálhatósága.

Lehetőség szerint előbb írj olyan regressziós tesztet, amely a jelenlegi upstream kód releváns hibáját reprodukálja, majd bizonyítsd, hogy a módosítás után sikeres. Ne gyárts mesterséges hibát, ha a vizsgált viselkedés már megfelelő.

A tesztek ne érintsék a fejlesztő tényleges Mailcow-környezetét vagy munkarepositoryjának Git-állapotát. Az ideiglenes fájlokat takarítsák el, sikertelenség esetén adjanak nem nulla kilépési kódot, és különítsék el a PASS/FAIL/SKIP eredményeket. Legyenek később GitLab CI-ben is futtathatók.

A mockolt teszt nem bizonyít teljes körű telepítési működést: pontosan dokumentáld, mely kódútvonalak futottak ténylegesen, és melyek csak szimuláltak.

## 5. Jogosultságok és korlátok

A lokális repositoryt elemezheted és módosíthatod, lokális teszteket futtathatsz. Ne pusholj, merge-elj, változtass távoli repositorybeállításokat vagy éles rendszert külön jóváhagyás nélkül. A tényleges munkarepositoryban ne hajts végre destruktív Git-műveleteket.

Csak akkor kérj pontosítást, ha a hiányzó információ érdemben akadályozza a biztonságos megoldást. Ne állj meg puszta elemzésnél: készítsd el a módosításokat és a teszteket.

## 6. Második fázis – csak elemzés

Készíts rövid, elkülönített javaslatot a Mailcow Docker image-ek későbbi, vállalati Artifactoryból történő kiszolgálására. Térj ki a digest-alapú, reprodukálható tükrözésre, az amd64 platformra, a Compose image-hivatkozásokra és az ellenőrzésre. **Ebben a fázisban ne módosíts semmit a registry használatával kapcsolatban.**

## 7. Sikerkritériumok és átadás

A lokális fázis akkor kész, ha a minimális kódmódosítások elkészültek, a releváns GitLab-forrású működési tesztek sikeresek, a tesztkészlet reprodukálható, és minden nem ellenőrzött integrációs lépés dokumentált.

Add át:
1. A feltárt függőségeket fájl- és sorhivatkozással.
2. A választott megoldás műszaki indoklását.
3. Az áttekinthető Git diffet.
4. A tesztkészletet és az egyparancsos futtatási útmutatót.
5. A tényleges PASS/FAIL/SKIP eredményeket.
6. A későbbi VM-es integrációs tesztek tervét.
7. Az upstream-frissítések kontrollált integrációs folyamatát.
8. A második fázis Artifactory-javaslatát.

**Ne állíts teljes körű működést, ha csak statikus vagy lokális szimulációs tesztek készültek.**
