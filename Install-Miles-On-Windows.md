🚀 Download and Install Guide (Windows Detailed Install)

1. **Install Chocolatey (Windows Package Manager)**
   - Open PowerShell as Administrator:
     - Right-click the Start button.
     - Select "Windows PowerShell (Admin)", "Terminal (Admin)", or "Command Prompt (Admin)".
   - Type and enter the following command to install Chocolatey:
     ```
     Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
     ```
   - Type `A` when prompted to agree to the installation.
   - **Troubleshooting:**
     - If the installation fails, check your internet connection and ensure you're running PowerShell as Administrator.
     - If you see errors related to "ExecutionPolicy", retry the command or consult [Chocolatey's Troubleshooting Guide](https://chocolatey.org/docs/troubleshooting).

2. **Restart PowerShell Window**
   - Close the current PowerShell window.
   - Reopen PowerShell as Administrator to refresh the environment and recognize Chocolatey.

3. **Install Python 3.11**
   - In the new PowerShell (Admin) session, install Python by running:
     ```
     choco install python --version=3.11 -y
     ```
   - **Troubleshooting:**
     - If the installation fails, ensure Chocolatey is correctly installed by running `choco` and checking for a version number.
     - For issues specific to Python installation, visit [Python on Chocolatey](https://chocolatey.org/packages/python) for possible solutions.

4. **Create and Activate a Virtual Environment**
   - Navigate to C Drive for creating a project-specific environment. This project can be placed anywhere due to dynamic path recognition:
     ```
     cd C:\
     ```
   - Create a virtual environment named `Miles-env`:
     ```
     python -m venv Miles-env
     ```
   - **Troubleshooting:**
     - If you encounter an error during activation, ensure the path is correct and you're in the `C:\Miles-env` directory.
     - Ensure Python was installed correctly by running `python --version`.

5. **Install Git**
   - With the virtual environment active, install Git using Chocolatey:
     ```
     choco install git -y
     ```
   - After Git installation, **restart your computer** to complete the Git setup.
   - **Troubleshooting:**
     - If Git fails to install, run `choco list --local-only` to check if it's already installed or if there are conflicts with existing software.
     - Consult [Git on Chocolatey](https://chocolatey.org/packages/git) for further troubleshooting steps.

6. **After Restarting Your Computer**
   - Reopen PowerShell as Administrator.
   - Navigate back to your virtual environment:
     ```
     cd C:\Miles-env
     ```
   - Reactivate your virtual environment:
     ```
     .\Scripts\Activate
     ```

7. **Clone the Project Repository**
   - Ensure you're in the directory where you want the project cloned (should be inside `C:\Miles-env`), then run:
     ```
     git clone https://github.com/small-cactus/M.I.L.E.S.git
     ```
   - **Troubleshooting:**
     - Verify your internet connection and ensure Git was installed correctly by running `git --version`.

8. **Node.js and npm Installation**
   - Install Node.js (which includes npm) using Chocolatey:
     ```
     choco install nodejs -y
     ```
   - Verify the installation by running:
     ```
     node --version
     npm --version
     ```
   - **Troubleshooting:**
     - If Node.js or npm fail to install, ensure your PowerShell session is running as Administrator and that Chocolatey is functioning by running `choco --version`.
     - For detailed Node.js installation issues, visit [Node.js on Chocolatey](https://chocolatey.org/packages/nodejs).

9. **Prepare and Run the Setup Script**
   - Navigate to the project's setup script directory within the cloned repository:
     ```
     cd .\M.I.L.E.S\Miles-V2
     ```
   - Download python dependencies (one at a time):
     ```bash
     pip install wheel
     pip install requests
     pip install openai
     pip install spotipy
     pip install SpeechRecognition
     pip install gTTS
     pip install pydub
     pip install PyAudio
     pip install openwakeword
     pip install socketio
     pip install sympy
     pip install setuptools
     pip install bs4
     pip install TensorFlow
     pip install imageio
     pip install imageio-ffmpeg
     pip install Pillow 
     pip install openai-whisper
     ```
   - Run the setup script:
     ```
     start setup.bat
     ```
   - **Troubleshooting:**
     - If you encounter a script execution error, adjust your execution policy with:
       ```
       Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
       ```
     - Then, attempt to run the setup script again.

10. **Follow On-screen Instructions for Project Configuration**

- **Note:** For any Chocolatey package installation failure:
  - Check your internet connection.
  - Ensure you're running PowerShell as Administrator.
  - Run `choco clean --all` to clean Chocolatey's cache and try the installation again.
  - Consult the [Chocolatey Log](https://chocolatey.org/docs/troubleshooting#the-log-file) for specific error messages.

Remember, after completing these steps, your project environment is set up in `C:\Miles-env`. To run your project again in the future, navigate to this directory, activate your virtual environment, and follow your project's run instructions.

# Got it setup and wonder how to start it again?

🚀 Quick Start Guide (Run Project Again)

1. **Open PowerShell as Administrator**
   - Right-click the Start button.
   - Select "Windows PowerShell (Admin)", "Terminal (Admin)", or "Command Prompt (Admin)".

2. **Navigate to the Project Directory**
   - Replace `<PathToProject>` with the actual path to where your project is located. If you followed the initial setup instructions, it should be within `C:\Miles-env`.
     ```
     cd <PathToProject>\M.I.L.E.S\Miles-V2
     ```

3. **Activate the Virtual Environment**
   - Make sure you are in the root directory where `Miles-env` is located, then activate the virtual environment:
     ```
     .\Miles-env\Scripts\Activate
     ```

4. **Start the Project with npm**
   - Ensure npm packages are installed (if not, run `npm install` first).
   - Start the project:
     ```
     npm start
     ```

📘 **Note:**
- Always ensure your virtual environment (`Miles-env`) is activated before running the project to ensure all dependencies are correctly loaded.
- If you encounter any issues with `npm start`, verify that Node.js is installed (`node --version`) and npm packages are up-to-date (`npm update`).
***
### ⚠️ **Quick Fix for Known Issue:**
> :warning: **Issue:** Some users may experience an issue where Miles does not correctly recognize audio inputs due to an audio bitrate mismatch. This is particularly evident if you encounter errors or the system appears to be in a "Perpetual Listening for prompt" state. Follow the steps below to adjust your microphone settings on Windows:

1. **Open Control Panel**
   - Press ***Windows key + R*** to open the Run dialog, type `control`, and press Enter.

2. **Navigate to Sound Settings**
   - In Control Panel, set the view by to `Small icons` or `Large icons`, then click on `Sound`.

3. **Access the Recording Devices**
   - Go to the `Recording` tab to see the list of available microphones.

4. **Select Your Microphone**
   - Find and select the microphone you're using from the list, then click `Properties`.

5. **Change the Format in Advanced Settings**
   - In the Properties window, go to the `Advanced` tab.
   - Under `Default Format`, choose a high-quality option, such as `2 channel, 24 bit, 44100 Hz (Studio Quality)`.

6. **Apply the Changes**
   - Click `Apply`, then `OK` to save your settings. You may need to click `OK` again to exit out of the Sound settings.

7. **Restart Miles**
   - Close and reopen Miles so the changes can take effect.

> :bulb: **Note on Compatibility Issues:**
> Bluetooth devices, including AirPods, might not perform as expected with Miles due to recording limitations at a high enough audio bitrate. For optimal results, use a wired microphone or a Bluetooth device that supports high-quality audio formats, specifically at least 24 bit and 44100 Hz. This limitation arises from the Speech Recognition Library in Python, not Miles itself.
