# Arbeitsjournal Maturarbeit

## 27.02: 
Besprechung, Grobkonzept ausformuliert

## 02.04: 
- Recherche zu trainingsdaten, Notizen unter Training Data
- Vertrag ausgefüllt
- git repo erstellt
- Versucht an MedleyDB zu kommen --> Nachricht geschickt, warte auf Antwort
- MAESTRO heruntergeladen, mit erfolg

## 03.04: 
- Mit MAESTRO und librosa experimentiert, siehe /Training Data/MAESTRO testing script.py
- Konnte ohne weiteres dateien mit librosa öffnen, allerdings nicht plotten
    - Problem mit matplotlib? mit pycharm? mit librosa?

## 04.04:
- Plot Problem gelöst (plt.show() vergessen)
-  MIDI dateien importieren
    - Ziel: MIDI Ton anhand von sample/tick finden, um mit audio vergleichen zu können
    - MIDI dateien haben 2 tracks: einer mit metaMessages (tempo, tonart, etc.), einer mit töne
    - MIDI control_change:
        - control=64: sustain pedal
        - control=67: soft pedal
        - control change ignorieren?
    - MIDI time: Zeit seit letzter Message (in ticks)

## 06.04:
- Wichtig: msg pro track anschauen!!
    - falsch: for msg in get_midi(index)
    - richtig: for msg in get_midi(index).tracks[1]
    - track 0 ist metadata, track 1 sind messages
- note_at function hinzugefügt, gibt letzte midi note wieder anhand von gegebener Zeit (in ticks)
    - Was wenn mehrere noten gedruckt sind?

## 07.04: not_at function mit mehreren tönen:
- List mit aktiven notes
- Problem: note_off kommt nie vor in messages. Ersetzt mit note_on aber velocity = 0

## 09.04:
- Funktionen hinzugefügt, um vom aktuellen sample im audio zum entsprechenden tick im MIDI zu bekommen (und umgekehrt)
- WICHTIGE ÄNDERUNG: sample rate immer 22050!!! (default von librosa)
- Nächster Schritt: tests mit anderen algorithmen
- pYIN mit librosa auf ersten track angewendet (Ich weiss nicht ob es funktioniert aber egal)

    ```python
    f0, voiced_flag, voiced_probs = librosa.pyin(y, fmin=librosa.note_to_hz('C2'), fmax=librosa.note_to_hz('C7'))
    times = librosa.times_like(f0)


    D = librosa.amplitude_to_db(np.abs(librosa.stft(y)), ref=np.max)
    fig, ax = plt.subplots()
    img = librosa.display.specshow(D, x_axis='time', y_axis='log', ax=ax)
    ax.set(title='pYIN fundamental frequency estimation')
    fig.colorbar(img, ax=ax, format="%+2.f dB")
    ax.plot(times, f0, label='f0', color='cyan', linewidth=3)
    ax.legend(loc='upper right')
    plt.savefig(plot_savepath)
    ```

    1. 168 sekunden (2.8 Minuten)
    1. 119 sekunden (2 Minuten)
    1. Grafik generiert mit example code von librosa:
    
    ![alt text](pYINfirsttest.png)

    >Problem beim finden vom kurzesten Stück: get_piece_metadata gibt immer letztes Stück in der Liste wieder
        - Gelöst, hatte statt break pass geschrieben im for loop der durch rows ging

    Wie erwartet geht pYIN nicht sehr gut mit Polyphonie um. Ich habe einen sehr einfachen monophonischen test gemacht mit vier Noten. Das Resultat sieht sehr gut aus:

    ![alt text](simpleTestFreq.png)


---
### Überlegungen zur Architektur des Netzwerks
### [Pitch Detection with a Neural-Net Classifier](https://www.researchgate.net/profile/Ronald-Cole/publication/3314067_Pitch_detection_with_a_neural-net_classifier/links/56b2726608aed7ba3feddfd6/Pitch-detection-with-a-neural-net-classifier.pdf) (1991)

Benutzt Feedforward neural net mit 3-4 hidden layers. Aber: fokussiert auf Sprache

### [Pitch Estimation For Musical Note Recognition Using Artificial Neural Networks](https://d1wqtxts1xzle7.cloudfront.net/75107675/Pitch_estimation_for_musical_note_recogn20211124-9663-1ew7p00.pdf?1738450836=&response-content-disposition=inline%3B+filename%3DPitch_estimation_for_musical_note_recogn.pdf&Expires=1744242584&Signature=NFC3hgZQB2CVDJMcbzTsBVjp4aFQU8Qd5hmX9BwFG9XmQjXMYkOgMbQGRfWGY6TfN4iUiC7IHStFxOHABT~7nodLSJCNHMq-iaN2pwSNJIK6fPbhhuWRYGt2NYgI7y2ehVPv8NoI2HPwVm-yuglxyzfQtieiWI3rmtyuqMgU-8OxzGYOkernKzGqx8NqqW8IZ5Yii21t4Cp08ASS2LHQMHnEuyd4vGbk56tpOyGzpGJSMnHlVCKaL7u3R~CWLvMbY1fTIxODpaYVG1UUmTjmqFm~E~7jbIdSjOTXkR8uGEZCoKbxBsuCbMkOxNj-cxNJ9s5UzE--3PKtfvD0SLbLSQ__&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA) (2014)

Testet verschiedene Konfigurationen und optimiert nach besten Resultaten: 2 hidden layers mit 20 nodes im ersten und 10 nodes im zweiten.

Wäre nicht schwierig zum umsetzen wenn ich mit keras arbeite.

### [Pitch Estimation Enhancement Employing Neural Network- Based Music Prediction](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=1580fdf896ed433dbea2325b6fc2146417667849) (2002)

Braucht nur 1 hidden layer, aber sagt nicht wie viele nodes