# Meditate demo

The presentation setup for Meditate. The Muse headset and the controls stay on the computer, and the iPad shows the installation to the visitor. Each complete recording is saved to Firebase, and the iPad shows a QR code that opens that chart on the visitor's phone.

- `demo/control.html` runs on the computer in Chrome or Edge. It connects the Muse, shows how well each sensor touches the skin, and has the Start button.
- `demo/index.html` runs on the iPad in Safari. It shows the baseline, the recording and the chart. The same page opens on a phone from the QR code.
- `demo/firebase-config.js` holds the Firebase settings.
- `database.rules.json` holds the database rules.

## One-time Firebase setup

1. Go to [console.firebase.google.com](https://console.firebase.google.com), click **Create a project** and give it any name. Google Analytics is not needed. The free Spark plan is enough.
2. In the left menu, open **Build > Realtime Database** and click **Create Database**. Pick the location closest to New Haven (United States), then choose **Start in locked mode**.
3. In the database, open the **Rules** tab, replace everything with the contents of `database.rules.json` from this repository, and click **Publish**.
4. Open **Project settings** (the gear icon), scroll to **Your apps**, click the web icon `</>`, register an app (any nickname, no hosting), and copy the `firebaseConfig` values it shows.
5. Paste those values into `demo/firebase-config.js`. Check that `databaseURL` is there. If it is missing, copy it from the top of the Realtime Database page. Commit the file.

The values in `firebase-config.js` are meant to be public. The rules protect the data. Rooms can be read and written by anyone who knows the room code. A saved chart can be written once and never changed, and it can only be read by someone with its link. Nobody can list all the saved charts.

## On the day

1. Open `https://starmarb.github.io/eeg/demo/control.html` on the computer in Chrome.
2. Click **Open on iPad** and scan the code with the iPad camera, or type the address into Safari. Tap the iPad screen once. That tap allows sound and keeps the screen awake. For a cleaner look, use Safari's Share menu, **Add to Home Screen**, and open it from there. Guided Access (Settings > Accessibility) keeps visitors inside the page.
3. Click **Connect Muse** on the computer. Close the Muse app on any phone first, since the headset can only connect to one device.
4. Put the headset on the visitor. The four sensors turn green when they touch the skin well. **Start** turns on once all four have been good for three seconds. **Start anyway** is there for when one sensor will not settle.
5. The iPad runs the baseline instructions, then the 60 second recording, then shows the chart and its QR code. Click **Next visitor** to return the iPad to the start screen.

While a session runs, the Session card shows a small live copy of the iPad screen, how many frames a second the iPad is drawing, and what the drawing is doing. The Brainwaves panel shows focus against the threshold, each second's score, blinks, jaw or muscle tension, movement, motifs and flowers, and each band's share of the signal. Hover it to read any moment.

**Drawing sensitivity** changes how easily the drawing responds, and the iPad follows at once. Focus is measured as distance from each visitor's usual level, learned during the baseline, in units of how far it usually swings. 0 is usual. The standard is the best smoothed focus the visitor reaches during the baseline, and the scope draws while focus stays within the **Tolerance below the baseline's best**. With **Keep learning** on, the usual level follows the visitor through the minute, so a slow drift does not stop the drawing. Blinks and movement still count, at a lower weight. Three presets set everything at once. **Forgiving** allows 2.25 below the best with quick flowers, **Balanced** (the default) allows 1.50, and **Strict** allows 0.75 with the online version's timings. While recording, the iPad also paints the dancheong beam below the scope, one second at a time, so visitors see their brainwaves become pattern even while focus is low. The threshold used is stored with each chart, so a phone draws the same dashed line.

**Stop** ends a session early. Nothing is saved for a session that is stopped, cut short by the headset disconnecting, or missing more than six seconds of signal. A saved recording is listed under **Saved recordings** on the control page, with a link to open it.

The room code is remembered on both devices, so reloading either page reconnects them. **New room** on the pairing screen makes a fresh code.

## Testing on your computer

Before Firebase is set up, or with `?local` added to the address, the pages run in local mode. The control page and the display talk between tabs of the same browser, and nothing is sent to the database.

1. Get the files with `git fetch` and `git checkout demo-page` in your eeg folder.
2. In that folder, run `python3 -m http.server 8000`.
3. Open `http://localhost:8000/demo/preview.html` in Chrome. It shows the control page and an iPad-sized display side by side. **Run 12 times faster** turns a whole session into about ten seconds, and **iPad upright** switches the display to portrait.

Connect Muse works on localhost, so the real headset can be checked from the preview. In local mode the QR code only opens in the same browser, since a phone can't reach your computer's localhost.

## Notes

- Web Bluetooth only works in Chrome or Edge on a computer or Android, which is why the headset connects to the computer.
- The control page can sit in a background tab during the session. Keep the computer awake and the tab open.
- If the database does not answer within ten seconds when a recording ends, the iPad's QR code carries the whole chart inside the link instead. That chart is not saved to the database.
- Contact quality is judged by how much each sensor's signal varies over two seconds, ignoring blinks. The thresholds can be changed on the control page under **Contact thresholds**.
- To try everything without the headset, click **Use simulated signal** on the control page.
