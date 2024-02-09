🚀 Download and Install (Windows easy install)
1. **Install Chocolatey:**
   - Open PowerShell as Administrator by right-clicking the Start button, selecting "Windows PowerShell (Admin)", "Terminal (Admin), or "Command Prompt (Admin)".
   - Run the following command to install Chocolatey, a package manager for Windows, which will facilitate the installation of necessary software packages:
     ```powershell
     Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
     ```
     This command sets the execution policy to bypass for the current process to allow running scripts, then it sets the security protocol to handle modern encryption methods, and finally, it downloads and executes the Chocolatey installation script from its official website. This ensures a secure installation process for Chocolatey.
   - Wait for the installation to complete.

2. **Install Python 3.11:**
   - In the same PowerShell (Admin) window, run:
     ```powershell
     choco install python --version=3.11
     ```
   - Close and reopen PowerShell to refresh environment variables.

3. **Create Virtual Environment:**
   - Run:
     ```powershell
     python -m venv Miles-env
     ```

4. **Activate Virtual Environment:**
   - In PowerShell, navigate to the folder where you created `Miles-env`, then run:
     ```powershell
     .\Miles-env\Scripts\Activate
     ```

5. **Go to created folder (if not already there):**
   - If you're not in the `Miles-env` folder, navigate into it using:
     ```powershell
     cd Miles-env
     ```

6. **Install Git:**
   - Still in PowerShell (Admin), install Git using Chocolatey:
     ```powershell
     choco install git
     ```

7. **Clone the Repo:**
   - Ensure your virtual environment is activated. If it's not, activate it using the command from step 4. Then run:
     ```powershell
     git clone https://github.com/small-cactus/M.I.L.E.S.git
     ```

8. **Prepare to run setup script:**
   - Navigate to the project's setup script directory:
     ```powershell
     cd .\M.I.L.E.S\Miles-V2
     ```
9. **Finally, run the setup script:**
   - Execute the setup script by double clicking:
     ```powershell
     setup.bat
     ```
    - If you encounter an error stating that the script cannot be run because the execution of scripts is disabled on the system, run PowerShell as Administrator and set the execution policy with:
      ```powershell
      Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
      ```
    - Then, try running the setup script again.

10. **Config:**
    - 🥳 The app will guide you through setup once it's open. You'll need an OpenAI API key, Picovoice API key, Spotify client ID, Spotify Client Secret, Your city, and Your preferred Unit. All steps are included in the app setup.

- Note ⚠️: When I was testing this on windows for the first time, SO many things went wrong, I'm pretty sure I had an error for every step all because of windows issues, PLUS error handling on windows python is terrible, so treat this like a VERY VERY beta release, I'm only 50% sure everything works reliably...

- Your best friend for fixing errors will be ChatGPT, I literally cannot troubleshoot all of them here, there was too many errors to count.
