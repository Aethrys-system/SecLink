# Vérifier un téléchargement · Verify a download

Fichiers directs contrôlés le 28 décembre 2026. **Ne pas appliquer ces empreintes aux versions générées par Google Play.** Direct downloads only, not Google Play builds.

| Fichier | Octets | SHA-256 |
| --- | ---: | --- |
| SecLink-Peers-2.0.13-android.apk (113) | 158171468 | `4D518F81B23A27C38144D96C8C89D1938EA5FB4D052F78D0BF7BDBCA04BD6D82` |
| SecLink-Peers-2.0.22-win-x64.exe | 107565998 | `0E6D87062864AFA4D5B95A146F4C38C9384449F89F7F581832E163ECFE4A044A` |

Sous PowerShell, dans le dossier du fichier / PowerShell in your download folder:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\SecLink-Peers-2.0.13-android.apk'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\SecLink-Peers-2.0.22-win-x64.exe'
```

Comparez la ligne du fichier concerné au [manifeste officiel](https://seclink-peer-staging.web.app/version.json). Si l’empreinte diffère, n’exécutez pas le fichier. Le contrôle d’intégrité ne certifie pas l’auteur. L'installateur Windows n'est pas signé Authenticode. **Do not run mismatched downloads. A matching checksum is not a publisher signature.**

Certificat de signature Android de l’APK direct / Android signing certificate (SHA-256) : `E5F2B5B22B081E50EE2BC1D65A9CD2C586F0678CBDEE86300A82D08AFBAC2FC7`.

[Retour](README.md)
