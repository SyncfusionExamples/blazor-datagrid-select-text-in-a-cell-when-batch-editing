# Blazor DataGrid - Select Text in a Cell When Batch Editing

## Overview

This sample demonstrates how to automatically select the existing text in a cell editor when a user enters edit mode within the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). By default, the editor receives focus during editing, but users may need to manually select the current value before replacing it. This example customizes the editing workflow so that the existing text is selected automatically, allowing users to immediately begin typing and replace the current value. The approach improves data-entry efficiency in batch editing scenarios where frequent cell updates are performed.

## Key Features

- Demonstrates a Syncfusion Blazor DataGrid batch-editing scenario.
- Automatically selects existing text when a cell enters edit mode.
- Enables users to replace the current cell value immediately by typing.
- Improves editing efficiency by eliminating the need for manual text selection.
- Uses a dedicated implementation designed to customize the editor focus and selection behavior during Grid editing.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CellTextSelect.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CellTextSelect.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid editing documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/batch-editing

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
