# Airdyne Bridge

Webapp die de Airdyne-fanbike via Bluetooth (FTMS, Fitness Machine Service) uitleest en per meting naar een CSV logt: vermogen, cadans, snelheid, afstand en arbeid. Bedoeld voor Chrome op Android; geen installatie, geen account, geen tracking. Alle data blijft in het geheugen van de telefoon tot die handmatig wordt geëxporteerd.

## Gebruik per sessie

1. Open de pagina (GitHub Pages-URL, zie hieronder) in Chrome op Android (niet in de Vibe-app; die kan Bluetooth niet benutten). Bluetooth aan.
2. Trap even op de Airdyne zodat die ontwaakt, tik op Koppel (FTMS) en kies de Airdyne.
3. Tik op Start sessie vlak voor de warming-up; train; tik na de cooling-down op Stop sessie.
4. Tik op Deel CSV en kies Vibe, of Download CSV en deel het bestand later in de chat.

## GitHub Pages aanzetten (eenmalig)

1. Ga naar Settings, dan Pages.
2. Source: Deploy from a branch; Branch: main, map: / (root); Save.
3. De app staat daarna op de Pages-URL onderaan diezelfde instellingenpagina.

## Diagnose-modus

Ziet u de Airdyne niet bij het koppelen, of komen er geen metingen binnen, gebruik dan de Diagnose-modus: kies het apparaat, abonneer op elke karakteristiek met notificaties en exporteer de hex-log. Let op: Web Bluetooth kan alleen standaarddiensten tonen; een fabrikantprotocol is niet zichtbaar. Dan blijft de bleak-databrug op de Windows-pc de terugval (skill airdyne-bridge).

## CSV-formaat

Kolommen: t_s (seconden vanaf sessiestart), speed_kmh, cadence_rpm, power_w, avg_power_w, hr_bpm, total_distance_m (uint24 uit het apparaat, indien aanwezig), integrated_distance_m (eigen integratie uit snelheid, indien afstand ontbreekt), resistance, avg_speed_kmh, avg_cadence_rpm, flags, raw_hex (de volledige ruwe pakketten; altijd leidend bij twijfel over de parsing).

## Onderhoud

De parser volgt de FTMS-specificatie voor Indoor Bike Data (karakteristiek 0x2AD2). Kloppen de eenheden niet met het console (bijvoorbeeld cadens gehalveerd of verdubbeld), corrigeer dan de schaalfactor in parseIbd en gebruik de meegelegde raw_hex om eerdere sessies opnieuw te interpreteren. Dit bestand (index.html) is de bron van waarheid voor de webapp.