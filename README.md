# BEA — APK Android

APK Android (Trusted Web Activity) da rede social **BEA**, de HMD — Hacker do Marketing Digital.

- Pacote: `app.bea.social`
- Site: https://bea-lemon-rho.vercel.app
- APK publicado: https://bea-lemon-rho.vercel.app/bea.apk

## Build automático (GitHub Actions)

O workflow **Build BEA APK** (`.github/workflows/build-apk.yml`) compila o APK na nuvem, porque o Gradle não corre na máquina local (a sandbox bloqueia o TCP da JVM).

Para correr: separador **Actions → Build BEA APK → Run workflow**. O APK assinado sai como artefacto.

## Segredos necessários

Em **Settings → Secrets and variables → Actions**:

| Segredo | Valor |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | O ficheiro `bea-release.keystore` em base64 |
| `KEYSTORE_PASSWORD` | A senha da keystore |
| `KEY_ALIAS` | `bea` |
| `KEY_PASSWORD` | A senha da chave (a mesma da keystore) |

O APK sai sempre com a mesma chave de assinatura, por isso instala por cima das versões anteriores sem conflito.

## Versão

`versionCode` / `versionName` estão em `twa/app/build.gradle` (neste momento 5 / "5"). Para uma nova versão, subir o número aí e correr o workflow.
