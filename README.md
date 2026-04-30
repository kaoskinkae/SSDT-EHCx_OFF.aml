# SSDT-EHCx_OFF.aml
SSDT-EHCx_OFF
🔍 Why it DOES matter in Haswell
Haswell chipsets (Intel 8/9 series) still include:


<img width="536" height="643" alt="Captura de pantalla 2026-04-30 a las 14 18 46" src="https://github.com/user-attachments/assets/a8399aef-0cd7-43bf-806f-6c6020dea451" />

• EHCI controllers (EHC1/EHC2) → legacy USB 2.0

• XHCI controller → USB 3.0
Modern macOS (Sonoma or later) expects to work almost exclusively with XHCI.

The problem is that:
👉 EHCI can interfere with:

• USB mapping

• Missing ports

• 15-port limit

• Devices that don't work on USB 2.0

⚠️ What exactly does the SSDT
SSDT-EHCx_OFF.aml do?

• Disables EHC1 and EHC2

• Forces EVERYTHING to go through XHCI

H81H (Haswell chipset)
That's Intel 8 series (H81) → classic Hackintosh case.

🧠 Clear answer for your case
👉 YES, use SSDT-EHCx_OFF.aml on your H81H
🔍 Why it's important on your H81H
Your motherboard has:

• EHC1 and EHC2 → Legacy USB 2.0

• XHCI → Modern USB
On modern macOS: 👉 Everything should use XHCI
If you don't disable EHCI:

• ❌ Undetected USB ports

• ❌ Problems with USB 2.0

• ❌ Conflicts when doing USB mapping

• ❌ More problematic 15-port limit

✔️ Recommended configuration (pro)
For your setup:

• ✅ SSDT-EHCx_OFF.aml → ENABLED

• ✅ Custom USB mapping → REQUIRED

• ✅ XHCI as the primary controller
If you use OpenCore:

• Add it to ACPI -> Add

• And that's it

<img width="868" height="390" alt="Captura de pantalla 2026-04-30 a las 14 30 22" src="https://github.com/user-attachments/assets/69aeb9be-f0e1-47cf-b3fe-165f580394ed" />



⚠️ A detail many people miss:
If you DON'T use this SSDT on your H81: 👉 you might think everything works… but you'll experience:

• random crashes

• ports that disappear

• unstable USB 2.0

🎯 Direct conclusion
For your H81H + modern macOS:
👉 ✔️ SSDT-EHCx_OFF = highly recommended, almost mandatory
