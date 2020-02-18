### Overview

For some users, the app crashes while opening with a message like this:

> The requested security protocol is not supported

### Cause

You don't have .NET Framework 4.8 installed and the app is crashing before it can display a message explaining that you don't have it.

### Solution

[Install .NET Framework 4.8 from Microsoft.](https://dotnet.microsoft.com/download/dotnet-framework/net48).

A fix for this bug is going to be released soon, next weekend (Feb 22nd).