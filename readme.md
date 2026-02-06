# Tug of War with Azure Functions (C#)

A live, interactive tug-of-war game powered by Azure Functions — by **the bot lord**.

## About

This demo game teaches core concepts for building Azure Functions as a C# class library. It’s also a simple, interactive way to see Azure Functions in action.

Concepts covered:

- Function triggers
- Function input & output bindings
- Reverse proxies
- Serving static content via proxy
- Debugging with Visual Studio
- Application Insights

## Prerequisites

- **Visual Studio 2017** (Preview 15.3 or later) with Azure Functions tooling
- [Visual Studio 2017 Preview](https://www.visualstudio.com/vs/preview/) — include the _Azure development_ or _ASP.NET & Web Development_ workload
- [Azure Functions Tools](https://aka.ms/vs2017functiontools)

## Setup

1. Open the solution in Visual Studio, right‑click the project, and choose **Deploy to Azure** to deploy to your Azure subscription.
2. After deployment, create a storage container named **content** and upload everything from the _Client_ folder (e.g. with [Azure Storage Explorer](http://storageexplorer.com/)).
3. In _index.html_, update the “Instruct your players to visit” URL to your short URL or direct link to your _play.html_ page.

## How to play

1. On the home page (_index.html_), create two teams (e.g. Team A and Team B) and submit to start a new game.
2. Send players to _play.html_. They’ll see one button per team.
3. Split the room: one half taps one team’s button, the other half the other, as fast as they can.
4. Button presses are logged and shown in real time on the home page. When one team pulls ahead, the logo moves and a winner is shown.

## Screenshots

![Game Setup](_static/game-setup.png)  
_Creating teams_

![Player Interface](_static/game-interface.png)  
_Players tap their team button_

![Game Animation](_static/game-animation.gif)  
_Logo moves toward the team with more clicks_

## How it works

The app uses Azure Functions with Storage Queues, Table Storage, and Proxies.

![Architecture Diagram](_static/arch-diagram.png)  
_Diagram from [functions-visualizer.azurewebsites.net](https://functions-visualizer.azurewebsites.net/)_

## Resources

- [Azure Functions Documentation](https://docs.microsoft.com/en-us/azure/azure-functions/)
- [Azure Storage Explorer](http://storageexplorer.com/)
- [Visual Studio 2017 Preview](https://www.visualstudio.com/vs/preview/)
- [Azure Functions Tools](https://aka.ms/vs2017functiontools)
