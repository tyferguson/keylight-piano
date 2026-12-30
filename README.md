# Keylight · free Web MIDI pilot

Use a compatible browser to open index.html. On iPad try [MIDIWeb Browser](https://apps.apple.com/au/app/midiweb-browser/id6757226617) from 5of12. The developer describes the support purchases as optional. No subscription, Apple developer account, app signing or paid hosting is needed for this pilot. The browser is rated 16+ for unrestricted web access. Have an adult set it up and supervise use.

1. Open the HTTPS page **inside MIDIWeb**. Use Make Available Offline. Do not depend on a normal bookmark or a Safari Home Screen shortcut. Open the saved copy and run the remaining checks there.
2. Connect the piano directly via USB, headphones at the instrument, Local Control on and MIDI channel 1. Tap Connect MIDI and allow ordinary MIDI only. SysEx and microphone access are unnecessary. Pick the piano output if several are listed.
3. Check middle C (60), soft and loud notes, chords, releases, sustain down/up, demo audio, Stop, unplug and reconnect. A virtual port may be present even when the piano is absent. Check the actual endpoint names.
4. Mark several keys, quit the browser completely, switch to airplane mode, disable Wi-Fi, reopen the saved page, reconnect MIDI and verify the checked count, pedal and demo. Repeat after restarting the iPad. Losing access or key coverage is a failed test. Send no family data. Only the set of tested pitches is stored in localStorage. Nothing here backs it up.
5. Keep the working saved page when trying updates. Saved copies may use different storage. Browser offloading, clearing site data and uninstalling can lose results. The installer page's host can log ordinary page requests, including IP addresses. The program has no remote assets or background requests. The Source link is for a voluntary download from the online page.

The pilot runs in an existing browser. There is no separate installed Keylight icon or weekly provisioning cycle. The browser controls storage, permissions and MIDI timing. A successful desktop simulation cannot establish iPad behaviour. If MIDI or offline saves require payment, stop.

## Rebuild

Extract source.zip. Use Node 24, npm and Python 3.11+. Run `npm ci --ignore-scripts`, `npm run browser`, then `npm run test:browser` with Chrome installed. Only these browser commands apply to this focused archive. Deploy build/pages as static files. The web page is self-contained. source.zip provides the AGPL corresponding source and notices. The native iOS project has a separate build.

[Browser developer](https://midiweb.app/) · [Release notes](https://midiweb.app/release-notes/) · [GitHub Pages and request logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
