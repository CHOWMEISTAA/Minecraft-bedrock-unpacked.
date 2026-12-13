# Minecraft Bedrock Unpacked/Hex addresses for Bedrock
Just a repo for all the Hexidecimal addresses for reach, pov, and player render.
# Minecraft Bedrock Unpacked
## FOR 26.70 RIGHT NOW
Base: 0x7FF6E76D0000 \
Attack_Damage: 0xC048430 \
Hud_screen: 0x5D6BC10 
A reference collection of hexadecimal addresses and offsets observed in
**Minecraft Bedrock Edition 26.70**. The repository documents addresses for
reach, point of view, player rendering, HUD, and attack damage, along with
screenshots and a DLL used to produce the measurements.
> [!IMPORTANT]
> Addresses and offsets are **build-specific**. They may change with an update,
> even when only the minor or patch version changes. Use these values only as a
> point of reference and verify them against the currently running executable
> before relying on them.
Here is the dll i used for the screenshots. [bedrock_re_2670]
## Version and target
| Item | Value |
| --- | --- |
| Game | Minecraft Bedrock Edition |
| Target build | 26.70 (`1.26.7003.0 OK`) |
| Platform observed | Windows x64 |
| Image base | `0x7FF6E76D0000` |
The build string and base address shown in the screenshots provide the context
for the values below. Windows may choose a different base address through ASLR
when the process is launched, so a fixed base address should not be treated as
portable or permanent.
## Known addresses and offsets
| Feature | Address/offset | Relationship |
| --- | --- | --- |
| Attack damage / combat reach | `0xC048430` | `image_base + 0xC048430` |
| HUD screen | `0x5D6BC10` | `image_base + 0x5D6BC10` |
| UI system | `ScreenView` | Address and hit status shown in the screenshots |
| Camera FOV | `gfx_fov` | Address verification did not complete in the tested build |
| Player rendering | `humanoid` / `ActorRender` | Address verification did not complete in the tested build |
### Address calculation
For the target build, the runtime address is calculated by adding the value
from this table to the process image base:
```text
runtime_address = process_image_base + relative_address
```
Example:
```text
Attack damage: 0x7FF6E76D0000 + 0xC048430 = 0x7FF6F3718430
HUD screen:    0x7FF6E76D0000 + 0x5D6BC10 = 0x7FF6ED43BC10
```
> [!NOTE]
> The attack-damage and HUD values are recorded as relative offsets in the
> repository's screenshots. Confirm pointer levels, data types, and final
> runtime addresses in a debugger before using them in another tool.
## Screenshots
The screenshots show the target build, measured base address, and scan results
for each feature.
### HUD and attack damage
![HUD and attack damage address scan](Screenshot%202026-12-12%20200023.png)
This capture identifies the HUD screen offset and attack-damage offset for
build 26.70.
### DLL status and scan overview
![DLL status and address overview](Screenshot%202026-12-12%20193335.png)
This capture shows the DLL session, build verification, and the status of the
available address scans.
## Repository contents
| File | Purpose |
| --- | --- |
| [`README.md`](README.md) | Project documentation |
| [`bedrock_re_2670.dll`](bedrock_re_2670.dll) | Windows x64 DLL used during the 26.70 reverse-engineering session |
| [`Screenshot 2026-12-12 193335.png`](Screenshot%202026-12-12%20193335.png) | Build and scan overview |
| [`Screenshot 2026-12-12 200023.png`](Screenshot%202026-12-12%20200023.png) | HUD and attack-damage scan results |
| [`LICENSE`](LICENSE) | MIT license |
### DLL information
- **Filename:** `bedrock_re_2670.dll`
- **Format:** PE32+ (DLL), Windows x86-64
- **Approximate size:** 690 KB
- **SHA-256:** `004862849c2e3d0405685036f1f52bf1f803cb81e25cbaa1bac5173d2e41b07f`
The DLL is included as evidence/reference material for the measurements.
Treat any DLL downloaded from a repository as untrusted binary software: verify
its hash, scan it with an antivirus product, and run it only in an isolated
environment if you need to test it.
## Updating for a new game version
To keep this reference accurate:
1. Start from a clean, unmodified copy of the target game build.
2. Record the executable build number and process image base.
3. Search for each stable string or symbol used by the previous scan.
4. Use disassembly and a debugger to verify the correct structure, offset,
   and pointer chain.
5. Re-test the address across multiple launches to account for ASLR and
   different game states.
6. Update the README and screenshots with the new build number and values.
Avoid publishing player data or other personal information. The addresses in
this repository are for technical reference only.
## Contributing
Contributions are welcome when they improve accuracy or documentation.
Include the game build, Windows architecture, image base, relative offset,
verification steps, and a screenshot or test result with proposed changes.
When submitting a pull request, clearly distinguish:
- a static code offset from an instruction address;
- an RVA from a runtime address;
- a direct value from a pointer-chained value;
- a tested address from an unverified guess.
## License
This project is licensed under the [MIT License](LICENSE).
