# Meditate

Meditate turns your brainwaves into a chart in the style of dancheong, the painted decoration found on Korea's wooden temples and palaces.

It was made as a Senior Project for the Computer Science major at Yale University. The goal was to explore a more interactive and personal approach to cultural preservation. At the final presentation, visitors wore real EEG headsets and their brainwaves were recorded to create the art.

Try it here: https://starmarb.github.io/eeg/

The page can run on an eeg headset connected through bluetooth or a simulated signal.

## Experience
After starting a session, 
1. You sit still for about 30 seconds while the page reads your resting signal.
2. You then have 60 seconds to focus. While your focus holds, a flower from Korean Buddhist art is drawn on the screen. If you lose focus for more than a couple of seconds, the drawing starts to undo itself.
3. At the end, the recording is painted as a dancheong chart. You can turn it over to read the legend and the history behind it, download it as a PNG, or scan a QR code to open it on your phone.

Each type of brainwave has its own motif in the chart:

| Brainwave | Range | Motif |
| --- | --- | --- |
| Delta | 1 to 4 Hz | Turned leaves (번엽) |
| Theta | 4 to 8 Hz | Green flowers (녹화) |
| Alpha | 8 to 13 Hz | Wave lotus (파련) |
| Beta | 13 to 30 Hz | Scrolling vines (당초) |
| Gamma | 30 to 45 Hz | Plum blossom dots (매화점) |

A motif appears when a brainwave stays above its usual level for several seconds. Blinks, movement and noisy signals leave their own marks as well.

The focus score compares beta waves with alpha and theta waves, scaled to your own recording. It is a rough signal from a consumer headset, not a medical measurement.

## Using a headset

You will need a Muse headset and Chrome or Edge on a computer or Android phone. The code is written for the Muse 2016, Muse 2 and older Muse S. The Muse S Athena does not work yet because it sends data in a different format.

Close the Muse app on your phone before connecting, since the headset can only connect to one device at a time.

## Running it on your computer

There is nothing to install or build. You need Python 3 for the local server, and an internet connection for the fonts and QR code library.

```
git clone https://github.com/starmarb/eeg.git
cd eeg
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome.

To test quickly, open http://localhost:8000/#fast and choose the simulated signal. 

## The presentation demo

The `demo` folder has the version used for presenting in person. A computer connects to the headset and controls the session, and an iPad shows the artwork to the visitor. Finished charts are saved to Firebase so visitors can open them on their phones.

To see both screens side by side, run the local server and open http://localhost:8000/demo/preview.html. This does not use Firebase.

Setup steps are in [demo/README.md](demo/README.md).

## Files

- `index.html` is the whole online version, in one file.
- `demo/control.html` is the control page for the computer.
- `demo/index.html` is the display for the iPad.
- `demo/preview.html` shows the control page and display together for testing.
- `demo/firebase-config.js` has the Firebase settings.
- `database.rules.json` has the database rules.
- `firebase.json` tells Firebase where to find those rules.

## Privacy

The online version handles your brainwave data in your browser and does not save it to a server. The QR code holds the chart data inside the link itself, so anyone with the link can see the chart.

The demo saves completed recordings to a Firebase database. Anyone with the link to a saved chart can open it.

## About the art

The chart is a personal interpretation of dancheong, not a restoration or a copy of an existing work. The sources for the history and motifs are listed on the back of the chart.
