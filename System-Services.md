# System Services

## Windows

On windows, we need to run the Desktop Agent and Media Monitor separately.

- **Desktop Agent**: Can run **whether the user is logged in or not**.  This runs in the background and prevents a console window from appearing on every update.

- **Media Monitor**: Must run **after login** because it interacts with the user session.  If you run as background, it won't know what's playing.

You can use **Task Scheduler** to have the Desktop Agent and Media Monitor start automatically.

### Desktop Agent

1. Open **Task Scheduler** → **Create Task**.

2. Under **General**:
   - Name: `Desktop Agent`
   - Run whether user is logged in or not

3. Under **Triggers**:
   - New → Begin the task: `At log on`

4. Under **Actions**:
   - New → Action: `Start a program`
   - Program/script: `pythonw.exe`
   - Add arguments: `C:\Path\To\desktop-agent\main.py`
   - Start in: `C:\Path\To\desktop-agent\`

5. Save and provide your Windows password if prompted.


### Media Monitor

1. Open **Task Scheduler** → **Create Task**.

2. Under **General**:
   - Name: `Media Monitor`
   - Run only when user is logged on

3. Under **Triggers**:
   - New → Begin the task: `At log on`

4. Under **Actions**:
   - New → Action: `Start a program`
   - Program/script: `pythonw.exe`
   - Add arguments: `C:\Path\To\desktop-agent\helpers\windows_media_monitor.py`
   - Start in: `C:\Path\To\desktop-agent\`

5. Save.


### Notes

- Replace `C:\Path\To\desktop-agent\` with the actual path to your Desktop Agent installation folder (e.g., `C:\Users\YourName\desktop-agent\`).   

---

## Linux
On Linux you have different options for creating a service depending on your setup.

### Desktop
1. Use the os' `Autostart` feature in `System Settings`

2.
    A. If running natively, select the `service.sh` script inside of the `helpers` folder.

    B. If running inside a toolbox (container), use the `toolbox_service.sh` script inside of the `helpers` folder.

    C. If running in virtual python environment (venv) --- you're on your own for now!

3. Set the working directory to the root directory of desktop-agent

### Server
If running on a server you can create a systemd service. You can also go with this method on desktop if your os allows it.

1. Create service file
    ```bash
    sudo nano /etc/systemd/system/desktop-agent.service
    ```

2. Paste the following
    ```bash
    [Unit]
    Description=Desktop Agent Service
    After=network-online.target
    Wants=network-online.target

    [Service]

    Type=simple
    # The working directory of Desktop Agent
    WorkingDirectory=/path/to/desktop-agent
    ExecStart=/usr/bin/python3 /path/to/desktop-agent/main.py

    # Restart if it crashes
    Restart=on-failure
    RestartSec=5

    # Optional: run as a non-root user
    # User=myuser
    # Group=myuser

    [Install]
    WantedBy=multi-user.target
    ```
    > Replace `/path/to/desktop-agent` and `/path/to/desktop-agent/main.py` with your actual paths.

3. Save. (CTRL+X then ENTER)

4. Reload systemd
    ```bash
    sudo systemctl daemon-reload
    ```

5. Enable service on boot
    ```bash
    sudo systemctl enable desktop-agent.service
    ```

6. Start the service
    ```bash
    sudo systemctl start desktop-agent.service
    ```

- Bonus: View logs
    ```bash
    journalctl -u desktop-agent.service -f
    ```

#### Notes

If running inside of a python virtual environment (venv), you may need to create a wrapper script to launch the app inside the venv. Then run that script in the systemd service.