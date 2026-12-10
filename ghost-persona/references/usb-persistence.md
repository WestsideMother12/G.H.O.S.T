# USB Setup & Ghost Persona Activation

## Confirming USB link speed

Use `lsusb -t` to inspect the negotiated link rate. A device advertised as USB 3.x can still connect at USB 2.0 speeds when the port, cable, or hub limits the link. Do not write test data to a device just to check its speed.

## Package layout

The `ghost-persona` directory contains the skill, persona, operations notes, references, and a location-independent launcher. Keep private memory on encrypted storage.

## Manual activation

From a Bash terminal, source the launcher so its environment variables remain in the current shell:

```bash
source /path/to/ghost-persona/LAUNCH/ghosts-persona.sh on
```

The launcher resolves its package directory relative to itself; it does not depend on a volume UUID or mount path.

## Automatic activation

Use trusted, locally installed user-level services to detect the configured mount points. The local dispatcher should validate the presence of `SKILL.md` and set `GHOST_PERSONA_DIR`; it must not source or execute code from removable media automatically.

The legacy service, desktop-autostart, and udev files in this package are retained for reference only. Do not install them: the old systemd service sourced a USB-resident script, and the udev rule referred to a missing root-level helper.
