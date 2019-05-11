# Globales Koordinatensystem /Karte

Das globale Koordinatensystem geht in x von -5 m bis + 5 m und in y von 0 bis 10 m in 10 cm Raster

Jedes Feld hat einen Status und eine Wahrscheinlichkeitsdichte für diesen Status

x, y , typ, sicherheit

x, y in cm
typ: 0: unbekannt, 1: wand, 2: auto, 3: POI
sicherheit: Anzahl der gemeldeten Messungen

# Lokale Koordinatensystem

Jeder Bot muss basierend auf das globale Koordinatensystem sein Drehpunkt/Mittelpunkt jederzeit in globalen Koordinaten zurückgeben können

