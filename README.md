# Knorrie
 A Piggy bank for tracking the money you have, so you dont have to remember it or write it down somewhere 
 
it makes tracking your money fun and knorrie motivates you to put some money in him 

he begins sad and poor but the more money you put in him the happier he gets. His appearance changes to


## Gebruik

Knorrie is van de maker en is niet open source. Je mag de app gebruiken, maar niet kopiëren, aanpassen of verspreiden zonder toestemming. Zie [`LICENSE`](LICENSE).

## Installeren op Android

1. Open [`Knorrie.apk`](https://github.com/Plonqi/Knorrie/releases/latest/download/Knorrie.apk) op je telefoon (Android 8 of nieuwer).
2. Tik op het gedownloade bestand en sta installeren uit deze bron toe.

De app werkt ook zonder internet. Met wifi of mobiel internet zoekt hij naar een nieuwe versie en haalt die op; installeren bevestig je zelf. Je spaargeld staat alleen op je telefoon, behalve als je zelf synchroniseren aanzet.

## Spaardoelen

Je kunt meer doelen tegelijk hebben. Je saldo vult eerst het bovenste doel, de rest gaat naar het volgende. Geef je een datum op, dan zegt Knorrie hoeveel je per week moet sparen.

## Herinnering en feestdagen

In de app kun je een wekelijkse melding aanzetten op je zakgelddag. In december draagt Knorrie een kerstmuts, en op oudejaarsdag en nieuwjaarsdag is er vuurwerk.

## Zuinige stand

In Instellingen kun je **Zuinige stand** aanzetten. Dan staan de bewegende achtergrond en Knorries kleine bewegingen stil en is de glasvervaging uit. Knorrie reageert nog wel als je tikt. De stand geldt per toestel.

## De app installeren

Open je de site op een telefoon of tablet, dan vraagt een venster of je de app wilt. Kies je "Nee, later", dan komt de vraag terug als je de site opnieuw opent. Na "Ja, installeren" niet meer.

## Widgets

Zet je potje op je startscherm: kies in de app **Instellingen → Widget**, of houd je startscherm ingedrukt en kies **Widgets → Knorrie**. Er is een kleine en een grote. Ze volgen de lichte of donkere stand van je telefoon en zijn op Samsung wazig; op andere telefoons schemert de achtergrond erdoorheen. Staat je saldo verborgen, dan verbergt de widget het ook.

## Synchroniseren

Tik bij **Instellingen → Persoonlijke code** op **Synchroniseer**. Knorrie maakt dan een code van 16 letters, zoals `abcd-efgh-jkmn-pqrs`. Vul die in op je andere toestel en tik daar ook op **Synchroniseer**. Daarna gaat het vanzelf. Deel de code met niemand: wie hem kent, kan bij je spaargeld.

Oude, kortere codes blijven werken. Heb je er zo een, dan staat er een knop **Maak een langere code**. Vul de nieuwe code daarna ook in op je andere toestellen.

Je gegevens worden op je toestel versleuteld voordat ze naar de opslagplek gaan ([`sync/worker.js`](sync/worker.js), een Cloudflare Worker met een database in Europa). Je code wordt nooit verstuurd.

Liever zonder internet? Kies op het ene toestel **Instellingen → Kopieer sync-code** en op het andere **Instellingen → Plak sync-code**.

De website telt bezoeken met Cloudflare Web Analytics. De app doet dat niet, en je spaargeld gaat daar nooit in mee.

## De app bouwen

De app staat in [`android/`](android) en gebruikt dezelfde `index.html` als de website. Verhoog bij elke nieuwe versie `versionCode` en `versionName` in `versie.json`, en daarna:

```
cd android
gradle assembleRelease    # app/build/outputs/apk/release/
```

Zet voor het ondertekenen `keystore.properties` en `knorrie-sleutel.p12` in `android/`. Die staan bewust niet op GitHub: alleen met dezelfde sleutel kan een nieuwe versie over de oude heen.
