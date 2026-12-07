# ReverseProxy

A small ASP.NET Core (.NET 5) reverse proxy. It forwards each incoming HTTP request to a target server of your choice and returns the response, copying the status code and headers.

## Choose your target

You decide where requests go. Set the target in `BuildTargetUri` in `src/ReverseProxyMiddleware.cs`, which builds the destination URI for each incoming request. It has access to the request path and query string, so you can point it at a single backend or route different requests to different servers.

## Run

Requires the [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0). .NET 5 is out of support, so to run it on a current .NET, retarget `src/ReverseProxyApplication.csproj`.

```bash
cd src
dotnet run
```

By default it listens on `http://localhost:5000` and `https://localhost:5001`.
