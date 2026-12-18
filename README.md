# digital_facility-assets

Public media for the development tools of `digital_facility`. Each file is attached to a release, and Nix fetches it by URL and hash, so nothing here changes once published: a new version is a new release.

## demo-voices-v1

The voices of the demo Participants that `just dev --participants` adds to a Call. Each was synthesised once with [Piper](https://github.com/OHF-Voice/piper1-gpl) 1.8.0 and encoded as mono Opus at 32 kbit/s.

| File | Piper voice | Line |
| --- | --- | --- |
| `alice.opus` | `en_US-kristin-medium` | The beam has been steady since this morning, so I think we can trust these counts. The diffraction peak sits where we expected it. If we warm the sample by another ten kelvin, we should start to see the sodium atoms move. |
| `bob.opus` | `en_US-norman-medium` | I have been looking at the last scan, and the background is lower than yesterday. Let's keep the same angle and measure for a little longer. After that, I would like to compare it with the clean copper surface. |

Both voices were trained from scratch on public-domain LibriVox recordings, as their model cards in [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) say.

To make a new version:

```sh
piper -m en_US-kristin-medium.onnx -f alice.wav < alice.txt
ffmpeg -i alice.wav -ac 1 -c:a libopus -b:a 32k alice.opus
```

then attach the files to a new release and update the URLs and hashes in `digital_facility`.
