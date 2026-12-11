# Rapid Fire T43

**Current Windows pre-release: 0.4.288**  
**OBDX Pro GT only | Bench and in-car use**

Each Rapid Fire T43 app is specific to its named adapter. This release uses the OBDX Pro GT direct COM connection.

Download the pre-release package from [Releases](https://github.com/RapidFire-001/rapid-fire-t43/releases). Extract the complete ZIP to a writable Windows folder and keep the executable's supplied filename.

## User guide

[Read the Windows user guide](Rapid%20Fire%20T43%20Windows%20User%20Guide%200.4.288.pdf).

The app includes Save OS and enrollment, calibration write and recovery, Change OS and supplied-BIN unresponsive recovery, Change VIN, vehicle fault codes and transmission adaptation commands. Follow each operation's confirmations and complete its required readback verification.

Start with voltage and controller identity, then Save OS and finish enrollment. Preserve a separate original and data folder for each physical controller.

The app evaluates the live controller and loads its built-in helpers without the old static OS fingerprint entry gate. Image integrity, live compatibility checks and post-write readback remain required.

Technical diagnostics are encrypted. Session diagnostics exports a private support report; nothing uploads automatically. Source code, build files and private support keys are not part of the distribution.

See [Quick start](QUICKSTART.md), [Help](HELP.md), [Compatibility](COMPATIBILITY.md), [Licence](LICENSE.txt) and [Third-party notices](THIRD-PARTY-NOTICES.txt).

## Microsoft Edge download notice

Microsoft Defender SmartScreen may warn that a new or infrequently downloaded app is unfamiliar. This executable has an embedded integrity seal but no Windows Authenticode publisher certificate, so Windows may show an unknown-publisher warning. A reputation warning is different from a named malware detection. If Edge or antivirus reports malware, send support the exact message and release version for investigation; do not assume it is a false positive. See [Microsoft's SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
