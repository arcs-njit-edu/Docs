---
title: Rclone
---
Rclone is a command-line program to manage files on cloud storage. It supports various cloud storage providers, including Google Drive and Microsoft OneDrive. This guide focuses on setting up Rclone to connect to cloud storage from Wulver without a GUI (Graphical User Interface), often referred to as a headless setup.

## Availability

=== "Wulver"

    ```python exec="on"
    import pandas as pd
    
    df = pd.read_csv('docs/assets/tables/module_wulver_rhel9.csv')
    soft = df.query('Software == "rclone"')
    print(soft.to_markdown(index=False))
    ```

## Configuring Rclone

Select your cloud storage provider below. The setup is similar for both: log in with an SSH tunnel, load the module, run the configuration wizard, and authorize Rclone in your web browser.

=== "Google Drive"

    ### Step 1: Log In to Wulver with an SSH Tunnel

    Google needs to send your login back to Rclone through your web browser. To make this work, open an SSH tunnel when you log in. Run this in the terminal on your local machine (not on Wulver), replacing `<UCID>` with your NJIT username:

    ```console
    ssh -L 53682:127.0.0.1:53682 <UCID>@wulver.njit.edu
    ```

    !!! warning

        Keep this terminal open and run all of the following steps in this same session. The tunnel only works for the login node it is connected to, so do not run Rclone in a different terminal.

    ### Step 2: Load Rclone Module

    ```console
    module load rclone
    ```

    ### Step 3: Running Rclone Configuration

    Start the Rclone configuration process by typing:

    ```console
    rclone config
    ```

    This command initiates a configuration wizard in the terminal. Follow these steps to configure a new remote connection to Google Drive:

    1. When prompted, choose `n` to create a new remote.
    2. Name your remote (for example, `gdrive`).
    3. Select the options for Google Drive as the type of storage to configure.
    4. When asked for a `client_id` and `client_secret`, you can leave these blank. Rclone will use its shared default key. If you have access to a Google API key, then you can use that.
    5. Choose `1` for full access scope, allowing Rclone to manage all files in your Google Drive.
    6. Leave the `service_account_file` blank. Press Enter.
    7. When asked, "Edit advanced config?" type in `n`.
    8. When the question "Use web browser to automatically authenticate? (or Use auto config?)" shows up, type in `y`. This works on Wulver because of the SSH tunnel you opened in Step 1.

    ```
    Use a web browser to automatically authenticate rclone with remote?
     * Say Y if the machine running rclone has a web browser you can use
     * Say N if running rclone on a (remote) machine without web browser access
    ```

    ### Step 4: Authorizing Rclone to Access Google Drive

    The configuration process will provide a URL for you to visit in your web browser. This step requires you to authorize Rclone to access your Google Drive:

    1. Copy the provided URL, e.g. `http://127.0.0.1:53682/auth?state=xxxxxxxxxxxx`, to the browser on your local machine.
    2. Log in to your Google account and grant the requested permissions.
    3. When the browser shows "Success", go back to the terminal. Rclone continues on its own. There is no code to copy or paste.

    ### Step 5: Finalizing Configuration

    Rclone will ask a few more questions to finish the setup:

    1. When asked, "Configure this as a Shared Drive (Team Drive)?" type in `n` for your personal Drive.
    2. When asked, "Keep this gdrive remote?" type in `y`.
    3. Type `q` to quit the configuration menu.

    You can then use `rclone listremotes` to see the configured remotes:

    ```console
    rclone listremotes
    ```

    ### Step 6: Using Rclone with Google Drive

    Now that Rclone is configured, you can start managing your Google Drive files from the command line. For example, to list directories in the root of your Google Drive:

    ```console
    rclone lsd gdrive:
    ```

    To copy a local directory to a Google Drive directory named `backup`:

    ```console
    rclone copy /home/source gdrive:backup
    ```

=== "OneDrive"

    !!! note "Note for NJIT accounts"

        NJIT Microsoft 365 accounts currently require admin approval before Rclone can access them. You can use a personal Microsoft account (for example, an outlook.com or hotmail.com address) to store and transfer your files.

    ### Step 1: Log In to Wulver with an SSH Tunnel

    Microsoft needs to send your login back to Rclone through your web browser. To make this work, open an SSH tunnel when you log in. Run this in the terminal on your local machine (not on Wulver), replacing `<UCID>` with your NJIT username:

    ```console
    ssh -L 53682:127.0.0.1:53682 <UCID>@wulver.njit.edu
    ```

    !!! warning

        Keep this terminal open and run all of the following steps in this same session. The tunnel only works for the login node it is connected to, so do not run Rclone in a different terminal.

    ### Step 2: Load Rclone Module

    ```console
    module load rclone
    ```

    ### Step 3: Running Rclone Configuration

    Start the Rclone configuration process by typing:

    ```console
    rclone config
    ```

    This command initiates a configuration wizard in the terminal. Follow these steps to configure a new remote connection to OneDrive:

    1. When prompted, choose `n` to create a new remote.
    2. Name your remote (for example, `onedrive`).
    3. Select Microsoft OneDrive as the type of storage to configure.
    4. When asked for a `client_id` and `client_secret`, leave these blank. Press Enter for each.
    5. When asked for the region, choose `1` for Microsoft Cloud Global.
    6. If asked for a `tenant`, leave it blank. Press Enter.
    7. When asked, "Edit advanced config?" type in `n`.
    8. When the question "Use web browser to automatically authenticate? (or Use auto config?)" shows up, type in `y`. This works on Wulver because of the SSH tunnel you opened in Step 1.

    ```
    Use a web browser to automatically authenticate rclone with remote?
     * Say Y if the machine running rclone has a web browser you can use
     * Say N if running rclone on a (remote) machine without web browser access
    ```

    ### Step 4: Authorizing Rclone to Access OneDrive

    The configuration process will provide a URL for you to visit in your web browser. This step requires you to authorize Rclone to access your OneDrive:

    1. Copy the provided URL, e.g. `http://127.0.0.1:53682/auth?state=xxxxxxxxxxxx`, to a private (incognito) browser window on your local machine.
    2. Enter the email address of your personal Microsoft account. If you are sent to the NJIT sign-in page, choose "Use another account" or "Personal account" on the Microsoft page.
    3. Grant the requested permissions.
    4. When the browser shows "Success", go back to the terminal.

    ### Step 5: Finalizing Configuration

    Rclone will ask a few more questions to finish the setup:

    1. When asked for the type of connection, choose "OneDrive Personal or Business".
    2. Choose your drive from the list. A personal account usually has one drive, called "OneDrive".
    3. When asked, "Drive OK?" type in `y`.
    4. When asked, "Keep this onedrive remote?" type in `y`.
    5. Type `q` to quit the configuration menu.

    You can then use `rclone listremotes` to see the configured remotes:

    ```console
    rclone listremotes
    ```

    ### Step 6: Using Rclone with OneDrive

    Now that Rclone is configured, you can start managing your OneDrive files from the command line. For example, to list directories in the root of your OneDrive:

    ```console
    rclone lsd onedrive:
    ```

    To copy a local directory to a OneDrive directory named `backup`:

    ```console
    rclone copy /home/source onedrive:backup
    ```

You've now set up Rclone to connect to your cloud storage from Wulver. This setup allows you to manage your cloud files using command-line tools, making it ideal for backups, automated scripts, and managing files on servers without a GUI.

## User Contributed Information

!!! info "Please help us improve this page"

    Users are invited to contribute helpful information and corrections through our [Github repository](https://github.com/arcs-njit-edu/Docs/issues).

