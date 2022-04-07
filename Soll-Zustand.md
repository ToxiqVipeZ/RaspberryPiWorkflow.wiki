## Shop:
- Variablen einer Bestellung:
   - bestellPos      - bei mehreren Artikeln, müssen diese auf verschiedene Positionen zugewiesen werden
      - artikelNr    - die Artikelnummer eines Produktes (zusammengesetzt aus weiteren Variabeln)
      - color        - die Farbe des Artikels
      - itemCount    - die Anzahl eines Produktes
      - ...

## Workstation:
- bestehend aus einem Raspberry Pi, welcher:
   - eine Aufgabe zugewiesen bekommt
   - nach der Zuweisung, den für die Station vorgesehene Teilekiste durch einen RFID-IN-Reader anmeldet
   - ^Arbeitsschritte dem Worker der Station darstellt
   - nach fertiggestellter Arbeit das Produkt/die Teilekiste, wieder an einem RFID-OUT-Reader anmeldet