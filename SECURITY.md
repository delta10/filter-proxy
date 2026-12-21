# Beveiliging

Dit document beschrijft de beveiligingsaspecten van het project. Verwijder het gedeelte dat niet van toepassing is op het project.

## Extern project

### Ondersteunde versies

<!-- Beschrijf welke versies beveiligingsupdates krijgen, bijvoorbeeld in een tabel met versie en ondersteuningsstatus. -->

### Beveiligingslekken melden

Meld een beveiligingslek nooit via een publieke issue. Zo blijft het lek niet onnodig zichtbaar voor kwaadwillenden.

Meld een beveiligingslek op de volgende manier:

1. Gebruik bij voorkeur de functie "Report a vulnerability" onder het tabblad "Security" van deze repository. Dat meldt het lek privé bij ons aan. Is deze functie niet beschikbaar? Volg dan onze [responsible-disclosureprocedure](https://www.delta10.nl/responsible-disclosure/).
2. Neem de volgende informatie op:
   - Een beschrijving van het lek en de mogelijke impact.
   - Stappen om het lek te reproduceren.
   - De versie of het onderdeel van het project waarop het lek van toepassing is.
   - Eventuele proof-of-concept-code, mits deze geen schade kan aanrichten.
3. Wij bevestigen de ontvangst binnen <!-- invullen: termijn, bijvoorbeeld 3 werkdagen -->.
4. Wij beoordelen het lek en houden je op de hoogte van de voortgang.
5. Wij maken het lek pas openbaar nadat er een oplossing beschikbaar is, en vermelden je naam als je dat wilt.

We vragen je om het lek niet openbaar te maken voordat wij een oplossing hebben uitgebracht.

## Intern project (zelf gehost)

Voor een intern project dat we zelf hosten, beschrijven we de volgende onderdelen.

### Authenticatie / autorisatie

<!-- Beschrijf hoe accounts worden uitgegeven, gewijzigd en ingetrokken -->

### Inlogprocedure

<!-- Beschrijf hoe de gebruiker inlogt. Is tweefactorauthenticatie verplicht? IP-whitelisting? -->

### Wachtwoordbeleid

<!-- Beschrijf het wachtwoordbeleid. -->

### Cryptografiebeleid

<!-- Beschrijf welke cryptografie wordt gebruikt. Wachtwoordhashing, SSL / TLS en versleuteling in rust. -->

### Back-upbeleid

<!-- Beschrijf hoe back-ups worden gemaakt. Hoelang worden back-ups bewaard? Hoe vaak testen we back-ups? Hoe controleren we de beveiliging van de applicatie? -->
