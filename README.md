# Theme Switching in Blazor WASM App

This repository contains a sample Blazor WebAssembly application demonstrating how to switch themes dynamically in a .NET 10 Blazor app using a shared layout, a Syncfusion theme selector, and runtime stylesheet updates.

## Features

- **Dynamic Theme Switching**: Updates the active Blazor theme without reloading the app
- **Built-in Theme Selection**: Provides a DropDownList with light, dark, and high-contrast theme options
- **Shared Layout Experience**: Keeps the theme switcher available across all pages
- **Runtime Style Loading**: Uses a JavaScript helper to swap the theme stylesheet on demand
- **Blazor Routing and Interactivity**: Includes sample pages for navigation and basic component behavior

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BlazorApp.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BlazorApp.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

- [Apply Blazor Themes and Switch Dynamically](https://blazor.syncfusion.com/documentation/appearance/themes)
- [Theme Studio for Blazor components](https://blazor.syncfusion.com/documentation/appearance/theme-studio)