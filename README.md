# kernal-rebuild

Reconstrucción desde cero de **KERNAL_CLIENT58_BILE_27545.89.18** (build original por
Breiner Ramirez, 2026-11-10). Objetivo: poder recompilar una IPA equivalente desde
las fuentes `.m` sin depender de la Mac local del autor original.

## Estado

- Fase 1: **ingesta de fuentes y binarios de referencia** (hecho)
- Fase 2: crear `KernalMenu.xcodeproj` y compilar el primer framework en GitHub Actions macOS runner
- Fase 3: compilar el resto de frameworks Kernal y comparar binario a binario con los `*-built` de referencia
- Fase 4: wrapping del `.app`, firma y verificación final

## Estructura

| Carpeta | Qué contiene |
|---|---|
| `sources/candidate-access/` | Motor de transacción + sandbox-escape: `BileEscape.m/.h`, `KernalBileBridge.m`, `BridgeFixture.m`, `PrivateSealProbe.m` |
| `sources/candidate-native/` | 226 archivos ObjC: UI del menú, iteraciones r11-r28, fixtures, hooks de FF |
| `binaries/` | Referencias pre-compiladas por Breiner: `KernalMenu-built`, `KernalCompat-89.18-built`, `AccessCandidate-arm64.o`, `PrivateSealProbe` |
| `references/` | `signing-public.der` (clave pública del cert original), `phone-original-data.tar.gz` (backup del dispositivo) |
| `scripts/` | Scripts Node.js: `route-monitor.cjs`, `backup-current.cjs`, `lookup-current-game.cjs`, `export-head-own-container.cjs`, `read-phone-audit.cjs` |
| `ipas/` | `_SIGNED.ipa` (lista para instalar), `_UNSIGNED.ipa` (para re-firmar), `preseal-private.ipa` (pre-sello) |
| `docs/` | `RESULTADO.txt`, `PASOS_DOCUMENTADOS.json`, 15 plists de evidencia física, reports JSON |
| `workflows/` | Pipeline de build (pendiente de crear en `.github/workflows/`) |

## Artefactos de referencia

- IPA firmada SHA256: `5bd3f34a8267fa238db50afcab4565a0ac5655d564d52c3868c9d6a16a77cbdc`
- Build: `27545.89.18` (revision 89, client 58)
- Firma strict codesign: PASS
- Integridad nativa: PASS
- 80 Mach-Os contados
