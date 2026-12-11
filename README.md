# Windows C# .NET starter: Bank Account Opening Liveness Check

Add passive liveness and face matching to a bank or fintech account-opening flow.

Use this template to explore bank account opening liveness check with the FaceOnLive SDK on Windows (C# .NET).

## Prerequisites

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive Windows SDK package

## Use case notes

Account opening rules differ by country and by institution. Keep the liveness decision on the server and store only the outcome your compliance team needs, not raw images.

## Files

```
face-bank-account-opening-windows-dotnet/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/FaceVerifier.cs
├── BankAccountOpeningLiveness.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Why this starter

- Digital account opening for banks and neobanks
- Passive liveness with no extra user actions
- Audit-friendly match scores for compliance review
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8092, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Keep the engine files next to the built executable so the app finds them at startup.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows docs.
