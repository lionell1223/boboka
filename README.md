# boboka

Public release host for Eclipse loader library payloads.

## How to upload / replace the libs zip

1. Open **[Releases](../../releases)**.
2. Either edit the release `titenidosanlake`, or click **Draft a new release**.
3. Set/keep the tag `titenidosanlake`, then attach your password-protected zip as a release asset.
4. Click **Publish release** (or **Update release** when editing).
5. Put the asset URL in your loader server JSON `DOWNLOAD` field:

   `https://github.com/lionell1223/boboka/releases/download/titenidosanlake/<ASSET_FILENAME>`

## Notes

- The repo must stay **public** so the loader can download the asset without GitHub login.
- The zip must be encrypted with the loader's current zip password; the loader saves it as `payload.bin` and extracts it.
- To replace the libs zip: upload the new asset to a new release/tag, then update `DOWNLOAD` in your server JSON to the new asset URL.
