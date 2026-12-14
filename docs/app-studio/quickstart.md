# App Studio quickstart

https://docs.serverpod.dev/app-studio/quickstart

Build your idea into a full-stack app with App Studio and your AI coding editor, then share it publicly. You finish with an app that anyone can use on the web.## Before you startYou need:* A Mac with Apple silicon, a Windows PC, or a Linux PC.
* An AI coding editor (Antigravity, Claude Code, Codex, Cursor, OpenCode, or VS Code).## Set up App Studio1) **Download and open App Studio**

   [Download for macOS](https://serverpod.dev/appstudio-download/macos)
   [Download for Windows](https://serverpod.dev/appstudio-download/windows)
   [Download for Linux](https://serverpod.dev/appstudio-download/linux)

   On macOS, unzip the download, move App Studio to the **Applications** folder, and open it.

   On Windows, run the installer and open App Studio.

   On Linux, right-click the AppImage you downloaded and select **Properties**. Turn on **Executable as Program** or **Allow executing file as program**, then open App Studio.

   :::note

   If Git or curl isn't installed on Linux, App Studio shows a command to install them. Copy the command, run it in a terminal, then click **Check again**.

   :::

2) **Review the required tools**

   When App Studio opens, the **Set up your tools** window appears. It checks your computer for the tools required to build apps and marks the ones you already have as **Installed**.

   **macOS**

   Apple's command line tools, Flutter, and Serverpod

   **Windows**

   Developer Mode, Git for Windows, Flutter, and Serverpod

   **Linux**

   System packages, Flutter, and Serverpod

3) **Install the tools**

   Click **Install** to add the tools you don't have yet. The download can take several minutes.

   When setup finishes, the home screen opens, where you can create a new project or open an existing one.## Create a project1) **Start a new project**

   On the home screen, click **New Project**.

   ![The App Studio home screen with the New Project and Open Project buttons.](https://docs.serverpod.dev/img/app-studio/home-screen.webp)

2) **Enter the project details**

   Enter a **Project name**. Use lowercase letters, numbers, and underscores, starting with a letter.

   Under **Location**, click **Choose** and select the folder to save the project in.

   Under **External AI editor**, select your AI coding editor.

   Click **Create**.

   ![The New Project window with fields for the project name, the location, and the external AI editor.](https://docs.serverpod.dev/img/app-studio/new-project.webp)

3) **Wait for the project to start**

   App Studio builds and starts the sample app and its server. The first run takes a minute or two.

   While you wait, you can click **Prompt Generator** to turn your idea into a prompt, or click **Dismiss** to continue.

   When the project has started, the status shows **Running** and the sample app appears in the preview.

   ![App Studio with the status Running and the sample app in the preview.](https://docs.serverpod.dev/img/app-studio/sample-app-running.webp)

4) **Try the sample app**

   In the sample app, enter your name and click the **Send** icon or press **Enter**.

   The server responds with `Hello [your_name]`, which confirms that the app and its server are running.## Build your app1) **Open the project in your editor**

   In the App Studio toolbar, click the button for the editor you selected. For example, if you selected Claude Code, click **Open in Claude Code**.

2) **Prompt your agent**

   Enter your prompt to instruct the AI agent to build your app. If you don't have a prompt yet, try this example:

   ```text
   Build a modern CRM for a B2B sales team. Users can manage companies, contacts, and deals. Use a sleek theme with vibrant accent colors, compact layouts, and data-rich dashboards.
   ```

   As your agent builds, App Studio recompiles the app and updates the live preview with each change. Keep prompting your agent to make changes or add features.## Preview and test your appUse the controls at the top right of App Studio to test your app.![The restart buttons and the device, theme, and minimize buttons at the top right of App Studio.](https://docs.serverpod.dev/img/app-studio/preview-controls.webp)*   **Device buttons** switch between the mobile and desktop versions of your app.
*  **Theme buttons** switch between light and dark mode.
* **Hot restart** quickly restarts your app and server with the latest code.
* **Full restart** stops your app and server, then builds and starts them again.To learn more, see [Preview and test your app](https://docs.serverpod.dev/app-studio/preview-and-test.md).## Share your app publiclyYour app is now running on your computer. To share it with other people, publish it to [Serverpod Cloud](https://docs.serverpod.dev/cloud.md), which hosts it at a public web address.1) **Create a Serverpod Cloud account**

   [Sign up for Serverpod Cloud](https://console.serverpod.dev/). Your first Starter project includes a one-month [free trial](https://docs.serverpod.dev/cloud/concepts/plans-and-billing.md#free-trial), with no credit card required.

   If you already have an account, skip this step.

2) **Start publishing**

   In the App Studio toolbar, click **Publish to Cloud**.

   The **Publish to Serverpod Cloud** window opens, and your browser opens the Serverpod Cloud sign-in page.

   ![The Publish to Serverpod Cloud window, waiting for you to sign in to Serverpod Cloud in the browser.](https://docs.serverpod.dev/img/app-studio/publish-to-cloud.webp)

3) **Sign in and create a Serverpod Cloud project**

   In the browser, select your account.

   Enter a **Project ID**, which becomes part of your app's web address. The **Starter** plan is selected by default.

   Click **Launch Project**, then return to App Studio.

4) **Wait for the deployment to finish**

   The **Publish to Serverpod Cloud** window shows the deployment's progress.

   When it finishes, the window shows **Published to Serverpod Cloud**. Your app is live at the **Web** address, `https://<project-id>.serverpod.space`.

   ![The Published to Serverpod Cloud window with the Web, API, and Insights addresses of the deployed app.](https://docs.serverpod.dev/img/app-studio/published-to-cloud.webp)You built a full-stack Flutter and Serverpod app with App Studio and published it on the web. To view logs and metrics or add a custom domain, see [Manage your live app](https://docs.serverpod.dev/app-studio/deploy.md#manage-your-live-app).
