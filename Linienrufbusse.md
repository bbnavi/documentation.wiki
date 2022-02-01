# Linienrufbusse
_Rufbusse mit fester Route und festem Zeitplan, die aber nur fahren wenn man vorher anruft_

***

# Funktionsweise
OTP (OpenTripPlanner) Backend verwendet einen Berlin-Brandenburg-Ausschnitt + 30km aus dem [DELFI-GTFS-Datensatz Gitlab](https://gitlab.tpwd.de/tpwd/bb-navi/opentripplaner-berlin-brandenburg/-/blob/9dcddf9e5c035134105a444972b62f9d8dbdc86a/Dockerfile#L12) oder [DELFI-GTFS-Datensatz GitHub](https://github.com/bbnavi/opentripplaner-berlin-brandenburg/blob/766356adc66ba88f9b8a1777e74f6a7c5380c364/Dockerfile#L12)
//Welches Repo ist das aktuelle? 

Der Datensatz wird von gtfs-hub (Repo von Holger) erzeugt. Das ist ein großes Repo, deshalb hier der direkte [Link](https://github.com/mfdz/gtfs-hub/blob/d1338336ccecd884a727f7efe60fa4263513be6a/makefile#L154-L159) zum Ort wo der Datensatz erzeugt wird.

## Falsche Shapes
Wenn die Verbindung zwischen einzelnen Haltestellen nicht der Straße folgen, sondern die Haltestellen einfach per Luftlinie verbinden, dann fehlen diese Shapes im DELFI-Datensatz. 
Es kann sein, dass die Shapes aber im [VBB-Datensatz](https://daten.berlin.de/datensaetze/vbb-fahrplandaten-gtfs-bereichsscharf-und-mastscharf) auftauchen. Ist dies der Fall, dann hat der DELFI beim Zusammenfügen der regionalen Datensätze einen Fehler gemacht bzw. Shapes vergessen. Dies sollte in einem Github Issue dokumentiert werden: [hier](https://github.com/mfdz/GTFS-Issues/labels/DELFI)

## Falsche Abfahrtszeiten
In bbnavi werden andere Zeiten angezeigt, als auf der Seite der Fahrinformationen des VBB. 
[DELFI.BB.gtfs.zip](https://github.com/mfdz/gtfs-hub/blob/d1338336ccecd884a727f7efe60fa4263513be6a/makefile#L154-L159) sollte gecheckt werden: 
Sind die Daten wie oben gesagt abgebildet? 
* Wenn ja, dann liegt der Fehler vermutlich bei DELFI, dem VBB oder einem zuliefernden lokalen Verkehrsbetrieb. Bei uns vermutlich die UVG. Ihr Ansprechpartner sollte dann kontaktiert werden. 
* Wenn nein, dann gibt es vermutlich einen Bug in bbnavi. Bei Holger oder Jannis melden. 
