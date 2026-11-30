# Információs architektúra

Navigációs minta: tab bar, mert a 3 fő nézet – Helyiségek, Mai teendők, Háztartás – között egy kézzel, hüvelykujjal is azonnal lehet váltani

| # | Képernyő | Tartalom és cselekvések |
|---|---|---|
| 01 | Helyiségek (Főképernyő) | Szobák kártyái tisztasági állapottal, gyorsállapot-szűrő, + Új helyiség gomb |
| 02 | Helyiség részletei | Adott szoba teendőlistája, utolsó takarítás ideje, egykoppintásos kipipálás |
| 03 | Új helyiség / feladat | Szoba neve, ikon választása, alapteendők kiválasztása, Mentés gomb |
| 04 | Mai esedékesek | Automatikusan összegyűjtött sürgős feladatok minden szobából, gyors pipálás |
| 05 | Előzmények | Korábban elvégzett takarítások listája dátummal és végző személlyel |
| 06 | Háztartás / Beállítások | Lakótárs/pár meghívása kóddal, értesítések ki/be, profil |

A fő útvonal user flow-ja: img/user-flow.png
Megtervezett állapotok: betöltés (01 Helyiségek) · üres (01 Helyiségek – még nincs szoba) · hiba (03 Mentés – üres név) · siker (02 Helyiség – feladat kipipálva)
Drótvázak (Figma 03 Wireframes oldal): img/wireframes.png
