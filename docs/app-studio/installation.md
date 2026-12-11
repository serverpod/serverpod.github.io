# Installation

https://docs.serverpod.dev/app-studio/installation

Install App Studio on your computer, then let it set up the development tools required to build and run your apps.

## Before you start

You need:

- A Mac with Apple silicon, a Windows PC, or a Linux PC.
- An AI coding editor (Antigravity, Claude Code, Codex, Cursor, OpenCode, or VS Code).

## Install App Studio

1. **Download and open App Studio**

   **macOS**

   [Download for macOS](https://serverpod.dev/appstudio-download/macos)

   Unzip the download, move App Studio to the **Applications** folder, and open it.

   **Windows**

   [Download for Windows](https://serverpod.dev/appstudio-download/windows)

   Run the installer and open App Studio.

   **Linux**

   [Download for Linux](https://serverpod.dev/appstudio-download/linux)

   - Right-click the AppImage you downloaded and select **Properties**.
   - Turn on **Executable as Program** or **Allow executing file as program**.
   - Open App Studio.

   If Git or curl isn't installed, App Studio shows a command to install them. Copy the command, run it in a terminal, then click **Check again**.

## Set up your tools

1. **Review the required tools**

   When App Studio opens, the **Set up your tools** window appears. It checks your computer for the tools required to build apps and marks the ones you already have as **Installed**.

   **macOS**

   Apple's command line tools, Flutter, and Serverpod

   **Windows**

   Developer Mode, Git for Windows, Flutter, and Serverpod

   **Linux**

   System packages, Flutter, and Serverpod

2. **Install the tools**

   Click **Install** to add the tools you don't have yet. The download can take several minutes.

   If your computer asks for permission during setup, approve it.

   When setup finishes, the home screen opens, where you can create a new project or open an existing one.

   ![The App Studio home screen with the New Project and Open Project buttons.](https://docs.serverpod.dev/img/app-studio/home-screen.webp)

## Uninstall App Studio

1. **Start the uninstall**

   On macOS, open the **App Studio** menu in the menu bar and click **Uninstall**.

   On Windows, open the **Help** menu and click **Uninstall App Studio**.

2. **Choose the tools to remove**

   The window lists the tools App Studio installed, and all of them are selected except Developer Mode. Deselect any tool you want to keep, then click **Uninstall**.

3. **Remove the app**

   When you see that App Studio has been uninstalled, quit it.

   On macOS, drag App Studio to the Trash.

   On Windows, uninstall it from **Settings** > **Apps** > **Installed apps**.

Your projects stay in the folders where you saved them.

## Next steps

To start building your app, [create a project](https://docs.serverpod.dev/app-studio/build.md#create-a-project).
