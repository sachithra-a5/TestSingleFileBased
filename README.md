# Single File .NET Web API Example

This project demonstrates a minimal ASP.NET Core Web API using a single C# file.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) or newer installed
- Windows, macOS, or Linux
- Command line access (PowerShell, Command Prompt, or Terminal)

## How to Run

1. **Open a terminal** and navigate to the project folder:

   ```sh
   cd "d:\Test Projects\.NET\TestSingleFileBased"
   ```

2. **Run the single file directly:**

   ```sh
   dotnet run --project SingleFileApp.cs
   ```

   > If you get an error, try:
   >
   > ```sh
   > dotnet run SingleFileApp.cs
   > ```

3. **Access the endpoints:**

   - `GET /` — http://localhost:5000/
   - `GET /time` — http://localhost:5000/time
   - `GET /greet/{name}` — http://localhost:5000/greet/YourName
   - `POST /echo` — http://localhost:5000/echo (with a string body)

## Notes

- The default port is `5000`. If you want to use a different port, set the `ASPNETCORE_URLS` environment variable:

  ```sh
  set ASPNETCORE_URLS=http://localhost:5050
  dotnet run --project SingleFileApp.cs
  ```

- For more info on single-file .NET apps, see [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/core/tutorials/top-level-templates).
