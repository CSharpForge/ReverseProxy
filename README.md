# ReverseProxy

A small ASP.NET Core (.NET 5) middleware sample that forwards incoming HTTP requests to another server and returns the response, copying status codes and headers.

> **Status: unfinished sample.** The target address is not configured: `BuildTargetUri` in `src/ReverseProxyMiddleware.cs` currently builds the target from the request path only and has a comment saying to set the target URL there. Set it before using this for anything.

## Run

Requires the .NET 5 SDK (out of support; retarget `src/ReverseProxyApplication.csproj` to run it on a current .NET).

```bash
cd src
dotnet run
```
