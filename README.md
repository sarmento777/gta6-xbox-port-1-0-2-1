# Grand Theft Auto VI (GTA 6) Xbox Port v1.0.2.1

This repository records the reported release metadata for Grand Theft Auto VI (GTA 6) Xbox Port v1.0.2.1 and provides commands to verify local copies. The artifact details below are based on the supplied release information.

## Reported artifacts

According to PortWatch VI, the 208.5 GiB port package excludes the main executable. The executable is distributed separately in `early_xmas.zip`. [PortWatch VI tracker data](https://portwatch-vi.xyz/data/tracker.json)

| Artifact | Reported size | Expected SHA-256 |
| --- | --- | --- |
| Xbox Port v1.0.2.1 package | 208.5 GiB | No hash provided |
| `early_xmas.zip` | 57,145,661 bytes (57.1 MB) | `7545a2f7fb4b399cf8850987f087ed9a4d8499ddb6d6c2d642fd60c27f569730` |
| Executable inside the ZIP | Size not provided | `e95020b2fa4a721db3df59fdecf75621730ac559d8835252f6c3b658d5a08993` |

## Verify local files with PowerShell

Replace each path with the location of your local file. Each comparison returns `True` when the computed SHA-256 matches the reported value.

```powershell
(Get-FileHash -LiteralPath 'C:\Path\early_xmas.zip' -Algorithm SHA256).Hash -eq '7545a2f7fb4b399cf8850987f087ed9a4d8499ddb6d6c2d642fd60c27f569730'
(Get-FileHash -LiteralPath 'C:\Path\extracted-file.exe' -Algorithm SHA256).Hash -eq 'e95020b2fa4a721db3df59fdecf75621730ac559d8835252f6c3b658d5a08993'
```

A match establishes byte-for-byte agreement with the supplied digest. The publisher, authenticity, and behavior of the executable remain unverified. The BitTorrent IDs below identify torrent metadata and are separate from the file hashes above.

## Supplied BitTorrent metadata

### Grand Theft Auto VI (GTA 6) Xbox Port v1.0.2.1 package

```text
magnet:?xt=urn:btih:465d6a0eac381e68ca77115f44f19f0c968b9590&tr=udp://open.tracker.cl:1337/announce
```

### early_xmas.zip

```text
magnet:?xt=urn:btih:f47564105e54b1a327b46dcdcdd917b4c89b2269&dn=early_xmas.zip&xl=57145661&tr=udp://open.tracker.cl:1337/announce
```

- Reported ZIP password: `thankyoucyberleek`

## Supplied references

- [qBittorrent for Windows](https://sourceforge.net/projects/qbittorrent/files/qbittorrent-win32/)
- [PortWatch VI status](https://portwatch-vi.xyz/)
- [PortWatch VI mods](https://portwatch-vi.xyz/mods/)
- [VISE mods](https://vise.website/mods)
- [GTA6 Mods FR](https://gta6-mods.fr/)

## Inspection status

Publisher signatures, archive contents, executable format, build information, and runtime behavior remain unverified. The full port package has no supplied file manifest or package SHA-256.
