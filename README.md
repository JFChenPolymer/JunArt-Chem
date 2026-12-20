# JunArt Chem

Free software for chemistry figures, NMR spectra and graphs, from the Junfeng Chen Group (Polymer Chemistry), Department of Chemistry and Biochemistry, University of South Carolina.

*Developed by chemists. Designed for ChemArtists.*

Draw chemical structures, reaction schemes and mechanisms; process, analyse and predict NMR spectra; make graphs and curve fits from your data; and lay them out as journal-ready figures. You can export them as PNG, TIFF, PDF, SVG or PowerPoint slides.

New in 3.5 (the first public release since 2.25; it holds everything listed for 3.3 and 3.4 below): new graphs with 16 pt text, 12 pt symbols without a white edge and 3 pt lines; the peak finder finds dips; MALDI ladders that count only real peaks and give no Mn for a series that does not fit, with Cs⁺ and any cation; IC₅₀ in nM; reciprocal (1/T) axes the Arrhenius way round; legends kept off the data; layout pages at readable text sizes; shadows that no longer hide bonds; polymer repeat units that keep their N–H; graphs sent again to a figure update in place; AI connections that update themselves.

New in 3.4: **installers** for Windows and Mac (one file to double-click); one Help menu in all three modules with the language in **Help ▸ Language**; NMR titles 18 pt; scatter symbols without a white outline; 2D cross peaks that follow reference changes; DEPT spectra checked against the ¹³C spectrum; clear warnings when a qNMR window, a damaged JCAMP-DX file or a curve fit (IC₅₀, weighted fits) cannot give a trustworthy number; graphs placed in figures at the figure's text size; polymer reagents and repeat units in reaction tables.

New in 3.3 (3.1 and 3.2 were never published): the **NMR module** (JunArt NMR 1.3, built in) for Bruker, JEOL, Varian/Agilent, Magritek and JCAMP-DX data, with AI phase and baseline correction, multiplet analysis and journal-style reports; **Chemistry ▸ Predict NMR Spectrum** for a structure you drew (predicted spectra are drawn in brown); one language setting for all three modules; several tabs can be selected and closed together; and resizing a drawing scales its line widths by default. The automatic NMR analysis was checked on hundreds of public spectra, benchtop and aqueous samples included.

## Download (version 3.5)

Get the files from the **Releases** page (right side of this page, or the *Releases* link), or from **[jfchenpolymer.com/junart-chem](https://jfchenpolymer.com/junart-chem/)**:

| File | For |
|---|---|
| `JunArt-Chem-3.5-Windows-Setup.exe` | Windows 10 or 11 (64-bit): the installer, double-click it |
| `JunArt-Chem-3.5-Windows-x64.zip` | Windows 10 or 11 (64-bit), the same program without the installer: unzip, then double-click *Install JunArt Chem* |
| `JunArt-Chem-3.5-Mac-AppleSilicon.pkg` | Macs with Apple silicon (M1 or later): the installer, double-click it. Intel Macs are not supported. |
| `JunArt-Chem-3.5-Mac-AppleSilicon.zip` | The same Mac app without the installer: unzip, then double-click *Install JunArt Chem.command* |
| `JunArt-Chem-3.5-Web.html` | Any computer: download it and double-click to open it in a web browser. Nothing to install. |
| `JunArt-Chem-3.5-Handbook.pdf` | The user handbook (Part 17 is the NMR module; Part 18 lists what is new) |
| `JunArt-Chem-3.5-Flyer.pdf` | A one-page flyer |

Version numbers: 3.1 is the first release with the NMR module; later releases raise the second number (3.2, 3.3, 3.4, 3.5 …).

## Step-by-step guides with troubleshooting

How to install JunArt Chem and connect it to the Claude and ChatGPT desktop apps, with a troubleshooting table for every common message:

- [**Windows guide (PDF)**](JunArt-Chem-Install-Guide-Windows.pdf)
- [**Mac guide (PDF)**](JunArt-Chem-Install-Guide-Mac.pdf)

The guides use the 3.5 file names; the steps are the same for later versions.

## Installing: the security warning is expected

JunArt Chem is free. It is not signed with a paid Apple or Microsoft developer certificate, so Apple and Microsoft do not know who made it. The first time you install it, macOS or Windows warns you about an unverified developer. This is normal for free software from small developers. Allow it **only for files downloaded from this repository's Releases page or from jfchenpolymer.com/junart-chem**.

### Mac

1. Double-click **JunArt-Chem-3.5-Mac-AppleSilicon.pkg**. macOS says it cannot verify the developer. Click **Done** (not *Move to Trash*).
2. Open **Apple menu ▸ System Settings ▸ Privacy & Security**. Scroll down to **Security**, where there is a message about the JunArt Chem installer. Click **Open Anyway**, then confirm with **Open Anyway** and your password or Touch ID.
- On macOS 14 Sonoma and earlier, you can instead right-click the file, choose **Open**, then click **Open**.
3. In the installer, click **Continue**, **Agree** and **Install**, and enter your Mac password. If JunArt Chem is open, the installer asks you to quit it.
4. Open JunArt Chem from **Applications**. macOS does not ask again.

### Windows

1. Double-click **JunArt-Chem-3.5-Windows-Setup.exe**.
2. If a blue window says **"Windows protected your PC"** (Microsoft Defender SmartScreen), click **More info**, then **Run anyway**.
3. Click **Next**, **I Agree** and **Finish**. No administrator password is needed: JunArt Chem is installed for your Windows account, with a Start menu and a desktop shortcut.
4. JunArt Chem opens. Later, start it from the Start menu or the desktop shortcut. To remove it: **Settings ▸ Apps ▸ Installed apps ▸ JunArt Chem ▸ Uninstall**.

To update, install the new version over the old one; your settings and AI connections are kept.

If your institution manages your computer, its IT policy may block apps from unverified developers. In that case, ask your IT office, or use the web version, which needs no installation.

You can check that a download is complete and unchanged by comparing its SHA-256 checksum with the one listed in the release notes.

## Connecting the Claude or ChatGPT desktop app (and other AI apps)

1. In JunArt Chem, open the **AI** tab and click **Connect** next to **Claude desktop**, **ChatGPT desktop** and/or **LM Studio**. For DeepSeek's app and other apps with an MCP servers page, click **Show connection settings** and copy the fields into that app.
2. **Quit that app completely**, then open it again. It reads the new setting only when it starts.
- **Windows:** closing the window (×) does **not** quit Claude or ChatGPT; they keep running as an icon at the **bottom right of the taskbar**. Click the **^** arrow next to the clock, right-click the app's icon and choose **Quit**, then open the app again from the Start menu.
- **Mac:** press **Cmd+Q** with the app in front (the red close button only closes the window).
3. Check: in Claude's message box, click **+ ▸ Connectors**; JunArt Chem (junart-chem) is listed and switched on. In ChatGPT: **Settings ▸ MCP servers**.
4. Ask, for example: "Use JunArt Chem to draw caffeine and label it 1."

If Claude says it has no connector for JunArt Chem, the app was almost always closed but not quit: quit it as in step 2 and open it again. This needs the Claude or ChatGPT **desktop** app; the web versions cannot control programs on your computer. More help: the troubleshooting table in the guide for your computer.

## Privacy

JunArt Chem collects no data and has no accounts. Your figures and data stay on your computer.

Some features are optional and send information to other services, under those services' own terms and privacy policies:

- The AI features send your requests to ChatGPT (OpenAI), Claude (Anthropic) or the AI app you connect, using your own account.
- Structure look-ups by name use PubChem. Only the name, CAS number or InChI is sent, never your structures.
- NMR processing, analysis and prediction run on your computer; your spectra and structures are not sent anywhere.

## License

JunArt Chem is free to use under the **JunArt Chem License** ([LICENSE.txt](LICENSE.txt)):

- You may use it for anything, including commercial work.
- You may share unchanged copies free of charge.
- You may not sell it or share changed versions.
- Figures you make with it are yours.

The open-source components it includes are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## Disclaimer

JunArt Chem is provided free of charge and **"as is", without warranty of any kind**. You use it at your own risk. The authors are not liable for any damage, data loss or error arising from its use. You are responsible for checking every structure, name, calculation, statistic, curve fit, figure and exported file before you rely on it, including in publications, patents, regulatory, safety or clinical work. Output from the optional AI features can be wrong and must be checked in the same way. The installers are not signed or notarized by Apple or Microsoft, so download them only from this repository or from jfchenpolymer.com/junart-chem. ChatGPT, Claude, DeepSeek, LM Studio, PubChem and other names mentioned here are trademarks of their owners. They are named only to describe compatibility; no affiliation with, or endorsement by, any company, institution or employer is implied. The full terms are in [LICENSE.txt](LICENSE.txt); where this statement and the license differ, the license applies.

© 2026 Junfeng Chen
