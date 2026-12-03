# REVOLUTION ARCADE — APKs prontos (Releases)

> Build de 2026-12-01: inclui varredura de emuladores por prefixo (RetroArch aarch64, forks, versoes de loja), gamepad analogico/digital e snapshots por sistema.

Este repositorio publica os APKs PRONTOS do projeto REVOLUTION ARCADE.
Os downloads ficam na aba **Releases** (release `latest`) — publicos,
sem login.

| Arquivo | O que e |
|---|---|
| `advancemame*-debug.apk` | **REVOLUTION ARCADE** (front-end + MAME 0.106 embutido) |
| `RetroArch-1.22.2-*.apk` | RetroArch OFICIAL (arm64 e armv7) |
| `eden-latest.apk` | Eden (Switch 1) mais recente |
| `rpcs3-android-alpha7.apk` | PS3 no Android (RPCS3-Android) |
| `aps3e-2.43.apk` | PS3 no Android (APS3E) |
| `armsx3-1.7.3.apk` | PS2 no Android (ARMSX3) |

O workflow roda diariamente (e a cada push), puxando sempre o estado mais
recente do fonte do repositorio `Advmenu-plus-atualizado-` (onde esta o
codigo completo e o CI de desenvolvimento).

## O HBMAME Android (em desenvolvimento)
O HBMAME 0.289 (APK avulso + core libretro para o RetroArch) esta em
compilacao no CI de desenvolvimento; entra nesta release assim que fechar.

## Instalacao
1. Baixe o APK aqui na aba Releases
2. Instale no aparelho (permitir fontes desconhecidas)
3. ROMs nas pastas de sistema do cartao (arcade/, megadrive/, snes/,
   hbmame/, pgm/, ...)
4. Mídias (EmuMovies) em snapshot/ ou snapshot/<sistema>/
5. BIOS/firmware: instalar manualmente em cada emulador (RetroArch:
   Android/data/com.retroarch/files/system/)

---

REVOLUTION ARCADE — criado por EDSON MARQUES FERNANDO.
