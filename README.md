# Technische Grundlagen der KI

Praktikumsversuche aus dem Modul **Technische Grundlagen der KI** im Studiengang Angewandte Informatik an der HTWG Konstanz.

Das Repository enthält Jupyter-Notebooks mit Messdaten, Auswertungen und Visualisierungen.

## Versuche

### Versuch 1 – Infrarot-Abstandssensor

Kalibrierung und Auswertung eines Infrarot-Abstandssensors.

- Auswertung und Visualisierung von Messdaten
- Modellierung der Sensorkennlinie mittels linearer Regression
- Berechnung von Abständen anhand der Kalibrierfunktion
- Flächenberechnung unter Berücksichtigung der Messunsicherheiten

**Technologien:** Python, NumPy, Matplotlib, OpenPyXL


### Versuch 2 – Bildverarbeitung

Analyse und Korrektur digitaler Bilder.

- Untersuchung von Bildern und Pixelintensitäten
- Dunkelbildkorrektur
- Hellbildkorrektur anhand von Referenzaufnahmen
- Erkennung und Analyse fehlerhafter Pixel

**Technologien:** Python, NumPy, OpenCV, Matplotlib

### Versuch 3 – Fourieranalyse und Spracherkennung

Analyse akustischer Signale und Entwicklung eines
prototypenbasierten Spracherkenners für vier Sprachbefehle.

- Frequenzanalyse akustischer Signale mittels FFT
- Digitale Signalverarbeitung mit Triggerfunktion und Zero-Padding
- Windowing mit Gaußscher Fensterfunktion und überlappenden Fenstern
- Resampling von Audiosignalen
- Erstellung von Referenzspektren aus Trainingsdaten
- Implementierung der Bravais-Pearson-Korrelation
- Evaluation anhand unabhängiger Testdatensätze und Konfusionsmatrizen

**Technologien:** Python, NumPy, SciPy, Matplotlib, SoundDevice

### Versuch 4 – Lineare zeitinvariante Systeme

Untersuchung linearer zeitinvarianter Systeme im Zeit- und Frequenzbereich.

- Analyse der Sprungantwort anhand gemessener Spannungsverläufe
- Bestimmung der Impulsantwort durch numerische Differentiation
- Berechnung des Frequenzgangs mittels Fouriertransformation
- Darstellung des Amplituden- und Phasengangs im Bode-Diagramm
- Digitale Filterung von Audio- und Bildsignalen im Frequenzbereich
- Rekonstruktion gefilterter Signale mittels inverser Fouriertransformation

**Technologien:** Python, NumPy, SciPy, Matplotlib, Pandas

**Hinweis:** Die verwendete Musikdatei ist nicht im Repository enthalten.
Für die Audioverarbeitung muss eine eigene Audiodatei bereitgestellt werden.

## Ausführung

Voraussetzungen: Python 3 und Jupyter Notebook.

Abhängigkeiten installieren:

```bash
pip install -r requirements.txt
```

Jupyter Notebook starten:

```bash
jupyter notebook
```

Die Notebooks befinden sich in den jeweiligen Versuchsordnern und können dort ausgeführt werden.

## Projektstatus

Das Repository wird im Laufe des Semesters um weitere Praktikumsversuche ergänzt.
