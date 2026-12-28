# Sådan får du appen på telefonen

Appen skal ligge på en webadresse (https), før den kan installeres. Her bruges GitHub Pages, som er gratis.

## 1. Læg filerne op (gøres én gang, lettest på en computer)
1. Pak zip-filen ud.
2. Opret en gratis konto på github.com, og log ind.
3. Tryk på +, og vælg New repository. Kald det f.eks. `traening`, vælg Public, og tryk Create repository.
4. Tryk på "uploading an existing file", og træk alt indhold fra den udpakkede mappe ind, også mapperne `fonts` og `icons`. `index.html` skal ligge yderst.
5. Tryk Commit changes.
6. Gå til Settings > Pages. Vælg "Deploy from a branch", branch `main` og mappen `/ (root)`. Tryk Save.
7. Vent et par minutter. Adressen står øverst på siden, typisk https://ditnavn.github.io/traening/

Andre kan se appens kode, men ikke dine data. De bliver på din telefon.

## 2. Føj appen til hjemmeskærmen
- iPhone: Åbn adressen i Safari. Tryk på Del, og vælg Føj til hjemmeskærm.
- Android: Åbn adressen i Chrome. Tryk på menuen, og vælg Installer app eller Føj til startskærm.

Åbn appen fra ikonet, og brug den derfra fra start. På iPhone har Safari og appen på hjemmeskærmen hver sin lagring.

## Flere brugere
Alle bruger samme link. Første gang spørger appen om køn, alder, vægt, mål og træningsdage og laver en plan. Hver persons data ligger kun på deres egen telefon, så ingen kan se hinandens.

## 3. Pas på dine data
Tag en kopi under Profil > Eksportér en gang imellem. Sletter du appen eller browserens data, forsvinder dine data også.

## Opdateringer
Læg de nye filer op samme sted, og skriv det nye versionsnummer i `sw.js`, `app.js`, `style.css` og `index.html`. Det skal være ens alle fire steder. Appen spørger selv, om du vil opdatere.

## AI-skøn på mad (valgfrit)
Appen bruger en indbygget liste over danske fødevarer. Vil du have AI-skøn, skal en udvikler lave en lille serverfunktion, hvor API-nøglen ligger, og skrive dens adresse i `AI_URL` øverst i `app.js`. Læg aldrig nøglen i appen.
