# Binding List Data and Service URLs to the Blazor TreeView

This repository contains a quick‑start Blazor WebAssembly sample that demonstrates how to bind both local list data and remote service URLs to the Syncfusion [Blazor TreeView](https://www.syncfusion.com/blazor-components/blazor-treeview) component. This sample illustrates how hierarchical data structures can be rendered using the TreeView, showcasing both in‑memory data binding and dynamic loading from remote server endpoints.

## Overview

The purpose of this project is to help developers understand how to bind different data sources to the Syncfusion [Blazor TreeView](https://www.syncfusion.com/blazor-components/blazor-treeview) component. It provides examples for displaying hierarchical list data as well as retrieving tree data asynchronously from remote service URLs.

## Features

- **Hierarchical Data Binding** - Demonstrates how to bind local data collections to the TreeView component and display parent-child relationships.
- **Remote Data Integration** - Shows how to populate TreeView nodes dynamically using service URLs and remote data sources.
- **Expandable Tree Structure** - Enables users to navigate hierarchical data through expandable and collapsible nodes.
- **Automatic Child Node Loading** - Retrieves and displays child records based on the selected parent node.
- **DataManager Support** - Utilizes Syncfusion DataManager to connect with and manage remote data services.
- **Flexible Data Mapping** - Maps data fields such as node text, ID, parent ID, and child references to TreeView nodes.
- **Asynchronous Data Loading** - Loads data efficiently from web services to improve application responsiveness.
- **Large Dataset Handling** - Provides a scalable approach for displaying hierarchical data from local and remote sources.
- **Blazor TreeView Integration** - Demonstrates the configuration and usage of the Blazor TreeView component in a Blazor application.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`BindingListDataSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `BindingListDataSample.csproj` file is located.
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

**Documentation**: https://blazor.syncfusion.com/documentation/treeview/getting-started

**Watch Videos**:  https://www.syncfusion.com/tutorial-videos/blazor/treeview?title=binding-list-data-and-service-urls-to-the-blazor-treeview

**Online example**: https://blazor.syncfusion.com/demos/treeview/default-functionalities?theme=fluent2