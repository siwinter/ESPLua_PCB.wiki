Diese kleine Platine soll die beiden Motoren der in Isla verwendeten Ventilatoren ansteuern.
Dabei besteht diese "Ansteuerung" lediglich aus vier Optokopplern (PC4SF21YVZB), die jeweils mit eine 100 Ohm Vorwiderstand versehen sind.
Ausgangsseitig wird unmittelbar die 230V Netzspannung mit den Wicklungen der beiden Motoren verbunden.
Im Nachhinein scheinen mir die Bezeichnungen auf der Platine etwas irreführend (Version 0.2). Die richtige Beschaltung müsste wohl so sein, dass die Phase des Netzes mit dem gemeinsamen Pol auf Optokoppler-Ausgangsseite verbunden werden muss. Die Bezeichnung dieses Pols auf der Platine ist "N". Entsprechend sollten die einzelnen Ausgänge des Optokopplers (P1 .. P4) mit den einzelnen Wicklungen der Motoren verbunden werden. Die Farben dieser Leitungen sind wahrscheinlich rot, blau, schwarz und weiß. Die braune Ader ist wahrscheinlich der gemeinsame Rückleiter der Motorwicklungen und sollte mit dem Nullleiter des Netzes verbunden werden.

Einer der Ausgänge P1 bis P4 steuert den kleineren Motor, der den Ventilator hin- und herschwingen lässt. Man müsste ausprobieren, welche Farbe die entsprechende Ader hat.
Die anderen Ausgänge steuern verschiedene Geschwindigkeitsstufen des Ventilators.
**Es ist bei der Programmierung darauf zu achten, dass immer nur eine der zugehörigen Adern mit Strom versorgt wird. **
Wenn zwei der zugeordneten Optokoppler gleichzeitig durchgeschaltet werden, kann es angeblich zu einem Kurzschluss kommen.

Für den Schwingmotor gilt diese Einschränkung natürlich nicht. Er kann und sollte nur gemeinsam mit einem der anderen Optokoppler gleichzeitig betrieben werden. (Schwingen des Ventilators macht wenig Sinn, wenn er ausgeschaltet ist.  