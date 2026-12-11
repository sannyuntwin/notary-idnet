# Remote notary check (ID reader .NET)

Here is a ID reader .NET project in C# that handles this case. Verifies signers before a remote notarization session.

Live selfie during the session, matched to the ID the signer uploaded earlier.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Thanks for reading. Pull requests with small fixes are fine.
