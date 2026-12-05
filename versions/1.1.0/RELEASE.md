# Publicación — abuel-os 1.1.0

- **Fecha de versión:** 2026-11-21
- **Fecha de construcción:** 2026-11-22
- **Estado:** ISO construida; pendiente de probar el arranque y de publicar
- **Etiqueta:** `v1.1.0` (pendiente de crear)
- **Release:** (pendiente)
- **Fichero:** `abuelo-os-amd64.iso` / `abuelo-os-1.1.0.iso`
- **Tamaño:** 1.767.964.672 bytes (1,77 GB)
- **SHA256:** `78b6a7bccbf83574d919e33aad23eca04c5ef6d61aedf21819b71be4460a04de`

Artefacto construido en Debian 13 (WSL) con live-build 20250505 y chroot Debian
12 bookworm. Se subirá como adjunto de la release (no dentro del repositorio,
por tamaño).

## Comprobaciones

- [x] Build completado sin errores.
- [x] squashfs zstd generado (zstd, 1.611.122 KB de sistema de archivos).
- [x] SHA256 calculado.
- [ ] Arranque en VM (BIOS y UEFI).
- [ ] Arranque en hardware real.
- [ ] Medición de tiempos contra 1.0.9.
- [ ] Firma del paquete de actualización.
