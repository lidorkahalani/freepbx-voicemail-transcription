# FreePBX Voicemail Transcription (Google Cloud Speech-to-Text)

Adds a **text transcript of every voicemail** to the notification e-mail that FreePBX / Asterisk sends,
using the Google Cloud Speech-to-Text API. The WAV attachment is also converted to a smaller MP3.

```
Asterisk voicemail  ->  sendmail-gcloud  ->  Google Speech-to-Text  ->  e-mail with transcript + MP3
```

## Features

- Transcript inserted directly into the voicemail e-mail body
- Any language supported by Google (`he-IL` by default - change `LANGUAGE_CODE`)
- Attachment converted from WAV to MP3
- Temporary files are created in a private temp directory and always removed
- Works with `gcloud auth login` **or** a service-account key

## Requirements

- FreePBX / Asterisk on Linux (tested on CentOS/Sangoma 7)
- A Google Cloud project with **Cloud Speech-to-Text API** enabled
- [Google Cloud CLI (`gcloud`)](https://cloud.google.com/sdk/docs/install)
- `jq`, `sox` (with FLAC support), `lame`, `dos2unix` / `unix2dos`

```bash
yum install -y jq sox flac lame dos2unix
```

## Installation

1. **Copy the script**

   ```bash
   cp sendmail-gcloud /usr/sbin/sendmail-gcloud
   chown asterisk:asterisk /usr/sbin/sendmail-gcloud
   chmod 744 /usr/sbin/sendmail-gcloud
   chmod 755 /usr/bin/dos2unix /usr/bin/unix2dos
   ```

2. **Edit the configuration block** at the top of `/usr/sbin/sendmail-gcloud`:

   | Variable | Description |
   |---|---|
   | `LANGUAGE_CODE` | Recording language, e.g. `he-IL`, `en-US` |
   | `MAX_SECONDS` | Seconds of audio to transcribe (max 59 for the sync API) |
   | `CLOUDSDK_CONFIG` | gcloud config directory of the `asterisk` user |
   | `SERVICE_ACCOUNT_EMAIL` | *(optional)* **fill in your own service-account e-mail** |
   | `SERVICE_ACCOUNT_KEY` | *(optional)* path to the service-account JSON key |

3. **Connect the `asterisk` user to Google Cloud** - choose one:

   - Interactive login:
     ```bash
     su asterisk -s /bin/bash
     gcloud auth login          # open the URL, paste the verification code
     ```
   - Service account: create a JSON key in the Google Cloud console, copy it to the path set in
     `SERVICE_ACCOUNT_KEY` (readable only by `asterisk`), and fill in `SERVICE_ACCOUNT_EMAIL`.

4. **Point FreePBX to the script**

   *Settings -> Voicemail Admin -> Settings -> Email Config* -> set **Mail Command** to
   `/usr/sbin/sendmail-gcloud`, submit and apply.

5. Leave yourself a voicemail and check the e-mail.

## Troubleshooting

- Run the script by hand: `su asterisk -s /bin/bash -c '/usr/sbin/sendmail-gcloud < test.eml'`
- `gcloud ml speech recognize test.flac --language-code=he-IL` should return JSON
- Make sure the file has Unix line endings (`dos2unix /usr/sbin/sendmail-gcloud`)

## Credits

Adapted from community work:

- Original script by N. Bernaerts - <https://github.com/NicolasBernaerts/debian-scripts/tree/master/asterisk>
- Modified per <https://jrklein.com/2015/08/17/asterisk-voicemail-transcription-via-ibm-bluemix-speech-to-text-api/>
- Modified per <https://gist.github.com/lgaetz/2cd9c54fb1714e0d509f5f8215b3f5e6>
- Based on <https://gist.github.com/tony722/7c6d86be2e74fa10a1f344a4c2b093ea>

This version adds configurable language, service-account support, safer temp-file handling and documentation.

## License

The upstream script and blog posts carry no explicit license, so no license is granted here beyond what the
original authors allow. Shared for reference and documentation.

## Related

- [google-speech-to-text-transcription](https://github.com/lidorkahalani/google-speech-to-text-transcription) -
  transcribe local audio files from the command line.
