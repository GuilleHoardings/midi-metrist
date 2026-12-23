# MIDI Metrist

A specialized tool for analyzing rhythmic and dynamic evenness in piano scales. It is specifically designed to evaluate MIDI recordings of single-note patterns (such as quarter-note scales) played against a steady beat.

Unlike general MIDI timing tools, this analyzer focuses on the micro-consistency of technical execution, helping pianists identify finger-specific weaknesses and directional biases.

You can use the tool directly in your browser without any installation:
**[https://guillehoardings.github.io/midi-metrist/](https://guillehoardings.github.io/midi-metrist/)**


![Application Screenshot](screenshot.png)

## 🎹 Key Features

### 1. Performance Dashboard
- **Notes Count**: Total notes analyzed.
- **Avg |Offset|**: Average absolute timing error in milliseconds.
- **Timing Bias**: Average signed offset (+ late, − early), separating a constant shift from inconsistency.
- **Timing SD**: Standard deviation of offsets around the average, showing how consistent the timing is.
- **Late/Early %**: Percentage of notes outside the timing tolerance behind or ahead of the grid.
- **Velocity Spread**: Range between loudest and softest notes (lower = more even touch).
- **Timing OK**: Percentage of notes within the timing tolerance. Velocity outliers are evaluated separately.

### 2. Analysis Controls
- **MIDI Track Selection**: Choose which non-empty track to analyze instead of silently using the first one.
- **Grid Selection**: Analyze against quarter notes, eighth notes, sixteenth notes, or eighth-note triplets.
- **Grid Alignment**: Optionally align beat 1 to the first note to remove count-in latency.
- **Configurable Tolerances**: Set the timing tolerance (ms) and velocity tolerance separately.
- **Tempo-Map Aware**: Timing offsets use the MIDI tempo map, so later tempo changes are respected.

### 3. Interactive Piano Visualization
- **Scale Mapping**: Visualizes your performance on a virtual 88-key piano.
- **Directional Analysis**: Separate visualizations for ascending and descending scale patterns.
- **Crossing Detection**: Automatically identifies estimated finger crossings (thumb-under/finger-over) and highlights them with motion indicators. Fingering is currently estimated from a C-major pattern for the selected hand.
- **Outlier Marking**: Outlier notes keep their direction color and are highlighted with a red ring/outline instead of replacing their color.

### 4. Finger-Note Distribution Analysis
- **Pitch-Specific Data**: Distinguishes between octaves (e.g., C4 vs C5) to isolate range-specific technical weaknesses.
- **Directional Split**: Separate charts for ascending and descending movements to catch directional bias.
- **Micro-Timing**: Signed average offset with standard deviation and sample count, so consistent bias and variability are not hidden by separate early/late averages.

### 5. Timing Clouds by Pitch
- **One Point per Note**: Scatter summary plotting timing offset in milliseconds on the X axis and pitch on the Y axis.
- **Pitch Clouds**: Shows where (early or late) each pitch is usually played and how wide its timing spread is.
- **Visual Cues**: Points keep their direction color (ascending, descending, static), timing outliers are marked with a red outer ring, and the current tolerance is shown as a subtle band around 0 ms.
- **Linked Selection**: Click any point to select and inspect that note across the whole app.

### 6. Interactive Note Explorer
- **Linked Selection**: Select any note in the table, piano keyboard, pattern timeline, or velocity/offset/interval charts to highlight it everywhere and show its full details.
- **Filtering**: Filter notes by name, status (timing issue, velocity outlier, crossing, clean), direction, or estimated finger.
- **Sorting**: Sort the table by note, name, velocity, finger, target/actual time, offset, or status.
- **Selected Note Details**: Inspect direction, estimated fingering, signed offset, target vs. actual time, and velocity compared with the local median.

## 🛠️ Technical Stack

- **Core**: Vanilla JavaScript (HTML5/CSS3)
- **MIDI Parsing**: [@tonejs/midi](https://github.com/Tonejs/Midi)
- **Visualization**: [Chart.js](https://www.chartjs.org/)
- **Styling**: Premium CSS with Glassmorphism and CSS Grid/Flexbox

---
*Created for musicians looking to perfect their technical precision through data-driven practice.*
