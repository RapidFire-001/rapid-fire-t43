# Compatibility

Current Windows pre-release: 0.4.288. This app is specific to OBDX Pro GT using its direct COM connection and supports bench and in-car use.

The app checks adapter identity before controller traffic. It evaluates the live T43 and uses built-in helpers without the old static OS fingerprint entry gate. A readable VIN or a valid source file alone does not prove programming compatibility. Enrollment, live checks, image integrity and required full readback still apply.

Calibration writing requires a matching enrolled original and compatible full image. A separate saved original belongs to each physical controller even if VIN and OS numbers match. Supplied-BIN unresponsive recovery requires a functioning resident loader and an appropriate complete recovery image; it does not replace protected boot memory.
