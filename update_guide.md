# Update Guide for Hekatos

## Scope

Hekatos follows original hekate by CTCaer. The intended functional additions are:

1. The `ofw=1` launch option.
2. Separate 4GB and 8GB release packages, including activation of the existing upstream forced-8GB configuration.
3. Hekatos branding and release artwork.
4. The `Lockpick_RCM_Pro` payload pairing in Nyx and the INI templates.

Keep upstream structure, boot behavior, SDRAM tables, Minerva, Nyx, and modules unless a specific change is approved. Hekatos naming and release artwork are presentation customizations, not additional boot features. Preserve original hekate credits and identify Hekatos as an unofficial fork.

Three additions from earlier Hekatos builds are **not** part of the intended scope and must not be re-applied on the next upstream update:

- The Nyx warmboot extractor (`gui_warmboot.*`, `warmboot_tools.*`).
- The custom `pkg1_id_t.fuses` field and its table column.
- The silent BIS keygen path (`hos_bis_keygen_silent`).

They are dead or redundant: the warmboot extractor has no menu entry, and key extraction is covered by `Lockpick_RCM_Pro`. They have been removed from the source. Builds made before that cleanup are left as-is; do not reintroduce the patches.

This guide describes the intended update scope. It does not mean every existing source difference has already been reverted.

## Before Updating

- Compare the new upstream source with the current Hekatos source.
- Preserve the OFW handler and 4GB/8GB release wiring described below.
- Keep upstream firmware support and bundled binary assets aligned with the same official release.
- Do not carry additional feature patches forward automatically. The warmboot extractor, custom `pkg1_id_t.fuses` field, and silent BIS keygen must not be re-applied; see the scope section above.
- Build with devkitARM, not devkitA64. The toolchain must be on `PATH`, for example `export DEVKITARM=/opt/devkitpro/devkitARM` and `export PATH=$DEVKITARM/bin:$PATH`.
- Do not build, test, package, commit, or push without explicit user authorization.

## Update Workflow

There is no supported update script.

`update_hekate.py` was obsolete and has been deleted; do not recreate it. It replaced whole folders from upstream, which dropped the loader-side `CONFIG_DRAM_8GB` wiring, removed Nyx code that Hekatos keeps, applied the old `hekate-ext` branding, and never touched the `extras/` assets.

Use this document as the only reference. The repeatable sequence is:

1. Compare the Hekatos tree with the matching upstream tag, file by file, ignoring CRLF differences.
2. Classify every difference as intended (listed in this guide) or as an upstream change that still needs to be applied.
3. Apply the upstream changes and keep only the intended patches.
4. Refresh the `extras/` assets from the matching official release ZIP and compare hashes.
5. Bump `Versions.inc` and the version string in `bootloader/main.c`.
6. Build and package as described at the end of this guide.

## Required Functional Changes

| File | Change to preserve |
|---|---|
| `bootloader/hos/hos_config.c` | `_config_ofw()` handler and `ofw` config entry |
| `res/hekate_ipl_template.ini` | OFW launch entry |
| `Makefile` | 4GB/8GB build option, output names, and release targets |
| `loader/Makefile` | Translate `DRAM_8GB` into `CONFIG_DRAM_8GB` |
| `bootloader/main.c` | Initialize the reserved DRAM flag for the selected variant |
| `loader/loader.c` | Initialize the same flag in the compressed payload loader |

### OFW Launch Option

Source: [SaudiCraft's comment in hekate issue #1227](https://github.com/CTCaer/hekate/issues/1227#issuecomment-4169407061). Hekatos uses the same handler logic, with the config key shortened from `reboot_ofw=1` to `ofw=1` and the handler named `_config_ofw`. This is an adaptation of that proposal, not a new OFW boot implementation.

In `bootloader/hos/hos_config.c`, preserve this handler:

```c
static int _config_ofw(launch_ctxt_t *ctxt, const char *value)
{
	if (*value == '1')
	{
		power_set_state(REBOOT_BYPASS_FUSES);
		while (true)
			bpmp_halt();
	}
	return 0;
}
```

Register it in `_config_handlers[]` before the terminating entry:

```c
	{ "ofw",              _config_ofw },
	{ NULL, NULL },
```

Preserve the template entry in `res/hekate_ipl_template.ini`:

```ini
[100% Stock OFW]
ofw=1
```

This invokes the existing upstream reboot mechanism. Do not change other launch handlers or the CFW boot path as part of this addition.

### 4GB/8GB Release Wiring

Both the root `Makefile` and `loader/Makefile` must define:

```makefile
ifeq ($(DRAM_8GB),1)
CUSTOMDEFINES += -DCONFIG_DRAM_8GB=1
else
CUSTOMDEFINES += -DCONFIG_DRAM_8GB=0
endif
```

In both `bootloader/main.c` and `loader/loader.c`, preserve this initializer in `ipl_ver`:

```c
#if CONFIG_DRAM_8GB
	.rcfg.rsvd_flags   = RSVD_FLAG_DRAM_8GB,
#else
	.rcfg.rsvd_flags   = 0,
#endif
```

The loader copies its reserved configuration into the decompressed payload before booting it. Setting only the bootloader flag is insufficient: a zero flag from the loader overwrites it. An `_8gb` filename or an unused compiler define does not activate 8GB mode.

Preserve the existing upstream behavior:

- `ipl_main()` checks `RSVD_FLAG_DRAM_8GB` and calls `fuse_force_8gb_dramid()` before `hw_init()`.
- The payload passes its reserved flags to Nyx, which applies the same override.
- The 4GB build leaves the flag zero and uses normal fuse-based configuration.
- No separate custom SDRAM tables or Minerva/module patches are required for this wiring.

Regression confirmed on 2026-10-22: both flags previously remained zero even in the 8GB package. Upgraded hardware retaining a 4GB fuse ID therefore did not activate forced 8GB configuration. After fixing the loader and bootloader wiring, the user reported that the affected tester confirmed it works. This feedback covers that device, not every RAM model.

### Hekatos Branding

Presentation only. Keep these aligned with the Hekatos release:

| File | Change to preserve |
|---|---|
| `bootloader/main.c` | `menu_top` title |
| `bootloader/gfx/logos.c` | Hekatos boot logo data |
| `nyx/nyx_gui/frontend/gui.c` | Button label, tagline, and version prefix |
| `README.md` | Fork description, upstream credit, repository link |
| `bootlogo/`, `images/preview.png` | Release artwork |

### Lockpick_RCM_Pro Pairing

Hekatos is paired with `Lockpick_RCM_Pro.bin` instead of upstream `Lockpick_RCM.bin`:

| File | Change to preserve |
|---|---|
| `nyx/nyx_gui/frontend/gui_info.c` | Payload name and missing-payload warning |
| `res/hekate_ipl_template.ini` | `[Lockpick RCM]` payload entry |
| `res/patches_template.ini` | `[Lockpick_RCM_Pro]` entry |

## Release Packaging and Official Assets

Preserve the existing `release-4gb`, `release-8gb`, and `release` targets. Each variant's release target performs a clean build. Each package must contain the matching variant as both `payload.bin` and `bootloader/update.bin`, together with its required bootloader files.

Keep bundled assets aligned with the matching official hekate release, especially:

```text
extras/sys/emummc.kipm
extras/sys/res.pak
extras/sys/thk.bin
extras/sys/l4t/*.bin
```

Stale `emummc.kipm` can cause emuMMC to black screen on newer HOS even while sysMMC CFW works. Compare the bundled and packaged copies with the matching official release.

Also compare `extras/sys/l4t/sc7exit_b01.bin` byte-for-byte with the current official release ZIP, including both packaged variants. In [issue #1296](https://github.com/CTCaer/hekate/issues/1296), an incorrect 22.5.0 SAFE binary caused Mariko sleep failures; upstream corrected the ZIP without requiring a source change. File size and fuse header alone cannot identify the corrected binary. On 2026-10-22, the official 6.5.4 copy had SHA256 `2d8629e4e8fe8e7973b1cf5f0d0fa2e3614ede96a3e939f5508e5d807d8c7786`. Use the matching official release as the reference for future versions.

## Verification After an Update

Read-only source review:

- Confirm the OFW handler and table entry remain present.
- Confirm both Makefiles define the selected DRAM mode.
- Confirm both bootloader and loader initialize the reserved flag conditionally.
- Confirm the flag still reaches RAM initialization and Nyx.
- Confirm the Hekatos branding and `Lockpick_RCM_Pro` references are intact.
- Confirm the warmboot extractor, `pkg1_id_t.fuses` field, and silent BIS keygen were not carried forward.
- Confirm package names and contents match their selected variant.
- Review every other upstream difference instead of assuming it is required.

Run release commands only when explicitly authorized:

```bash
# Clean build and package both variants
rtk make release

# Or clean build and package one variant
rtk make release-4gb
rtk make release-8gb
```

For device verification of the 8GB fix, use the 8GB package on the corresponding RAM-upgraded hardware. Replace the payload actually used to boot, `bootloader/update.bin`, and the accompanying package files, then fully power off and boot again.

Where the raw fuse ID differs from the forced ID, Console Info should show `Forced DRAM Config 8GB`. This confirms selection of the forced configuration; device stability still requires hardware verification.

Do not run builds or tests merely because these commands appear in this guide.
