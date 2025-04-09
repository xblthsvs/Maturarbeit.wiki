# MAESTRO access script
A set of methods to use the MAESTRO dataset


## Metadata
You can get specific information of a specific piece from the metadata csv file using the ``get_piece_metadata`` method:

``get_piece_metadata(piece, field, path=maestro_metadata)``

### arguments:
- piece: index of the piece in the csv table
    >note: the table starts with a title row. Start with index 1 for the pieces

- field: the field in the row of the piece to get the information from
    - field = 0: ``canonical_composer``
    - field = 1: ``canonical_title``
    - field = 3: ``split``: the ``split`` field splits the database into training data ``train``, validation data ``validation`` or testing data ``test``
    - field = 4: ``year``
    - field = 5: ``midi_filename`` path to file starting from the maestro directory
    - field = 6: ``audio_filename`` path to file starting from the maestro directory
    - field = 7: ``duration`` in seconds

- path: path to the maestro dataset

### Output
Metadata as string


## Audio files
The ``get_audio`` method is used to load audio with a sample rate of 22.05 kHz given the index of the piece in the csv metadata table:

``get_audio(piece)``


## MIDI files
The ``get_midi`` method is used to load MIDI files given the index of the piece in the csv metadata table:

``get_midi(piece)``


---

The ``get_midi_length`` method returns the length of the piece in ticks:

``get_midi_lenth(midi)``


## Conversion
``sample2tick`` returns the corresponding MIDI tick to a given audio sample

``sample2tick(sample, midi, samplerate=22050)``

---
``tick2sample`` returns the corresponding audio sample to a given MIDI tick

``tick2sample(tick, midi, sample_rate=22050)``

## Notes
``note_at`` returns the MIDI note as an integer for a given time in MIDI ticks

``note_at(midi, time)``