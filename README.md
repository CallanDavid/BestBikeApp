# BestBikeApp

<sub>Documentation drafted with claude.ai</sub>

An ASP.NET Core MVC web app with Razor views - controller, views and static assets
wired up the standard MVC way rather than as a Minimal API.

## Running it

    dotnet run

Then open the URL printed in the console.

## Layout

- `Controllers/HomeController.cs` - the actions
- `Views/Home/` - `Index` and `Privacy`
- `Views/Shared/` - layout and error view
- `wwwroot/` - CSS, JS and libraries

Targets .NET 9.
