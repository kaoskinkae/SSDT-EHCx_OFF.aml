# SSDT-EHCx_OFF on Haswell H81H

> **Original work and credits**
>
> The H81H example draws on the **Hackintosh community’s** USB mapping work. The original release does not identify an individual author for the compiled table. [Dortania’s ACPI guide](https://dortania.github.io/Getting-Started-With-ACPI/) provides background on adapting SSDTs.

[![focus · Haswell](https://img.shields.io/badge/focus-Haswell-166b72?style=flat)](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/SSDT-EHCx_OFF.aml/total?label=downloads&color=385878)](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/releases)

This example explores disabling the legacy **EHC1** and **EHC2** USB controllers on an H81H system. The key question is which controller actually handles each physical port.

Example table — [SSDT-EHCx_OFF.aml.zip (v1.0)](https://github.com/kaoskinkae/SSDT-EHCx_OFF.aml/releases/tag/v1.0). The archived AML uses a fixed system-memory address (`0xFED1F418`). Its Darwin initialization method writes two disable bits. It does not search for controllers by name.

> **Hardware-specific register write.** A matching board family or device name alone is insufficient. Leave the table disabled unless you have independently confirmed the exact chipset register layout and USB routing. The file passed an offline compile check only.

## Establish a baseline

1. Keep a working USB boot option and a copy of the original EFI.
2. Test each port with a USB 2.0 device and, where applicable, a USB 3.0 device. Record the controller shown in IORegistry for each test.
3. Confirm the register mapping from hardware documentation. If a required port depends on EHCI, disabling it can leave that port unavailable.

<img width="536" height="643" alt="Screenshot" src="https://github.com/user-attachments/assets/a8399aef-0cd7-43bf-806f-6c6020dea451" />

<img width="868" height="390" alt="Screenshot" src="https://github.com/user-attachments/assets/69aeb9be-f0e1-47cf-b3fe-165f580394ed" />

## Test the table

Only after checking both the register mapping and routing, place `SSDT-EHCx_OFF.aml` in `EFI/OC/ACPI/` on a test EFI and enable its entry under **ACPI → Add**. Keep the existing USB map for the first comparison.

Repeat the same tests after rebooting. Include keyboard, mouse, internal USB devices and wake from sleep. If a port stops working, return to the original EFI. Disabling EHCI alone cannot guarantee XHCI routing or replace a board-specific USB map.

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#ssdt-ehcx_offaml) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
