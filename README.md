# CGI Number Comparison Game

A small .NET CGI application that generates two random numbers and asks the visitor to click the larger one. Each click starts a fresh CGI request, reports whether the answer was correct, and offers another round.

## Requirements

- .NET 8 SDK
- Linux x64 host
- Apache 2 with the `cgid` module enabled
- Permission to deploy an executable to the server's CGI directory

## Setup and run

1. Restore and publish the application:

   ```bash
   dotnet restore
   dotnet publish -c Release -r linux-x64 --self-contained true
   ```

2. Copy the published `game` executable to the Apache CGI directory (commonly `/usr/lib/cgi-bin/`) and make it executable.
3. Enable Apache CGI support and restart Apache.
4. Open `http://localhost/cgi-bin/game`.

The application reads `QUERY_STRING` from the CGI environment to distinguish correct and incorrect selections.

## Project structure

- `Program.cs` — generates the HTML game and handles answer query strings.
- `game.csproj` — .NET 8 project and Linux self-contained publishing settings.

## Category

Web Development — CGI Applications
