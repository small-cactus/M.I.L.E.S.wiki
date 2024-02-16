---

## 🚀 **Download and Install (Mac easy install)**

Follow these steps to get everything set up on your Mac:

1. **Install Homebrew:**  
    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

2. **Install Python 3.11:**  
    ```
    brew install python@3.11
    ```

3. **Create Virtual Environment:**  
    ```
    python3.11 -m venv Miles-env
    ```

4. **Activate Virtual Environment:**  
    ```
    source Miles-env/bin/activate
    ```

5. **Go to created folder:**  
    ```
    cd ~/Miles-env
    ```

6. **Install Git:**  
    ```
    brew install git
    ```

7. **Clone the Repo:**  
    ```
    git clone https://github.com/small-cactus/M.I.L.E.S.git
    ```

8. **Run setup script:**  
    Navigate to the script directory:
    ```
     cd ~/Miles-env/M.I.L.E.S/Miles-V2
    ```
    
    Next, make the script executable:
    ```
     chmod +x setup.sh
    ```
    
    Finally, run the setup script:
    ```
     ./setup.sh
    ```

9. **Config:**  
    🥳 The app will guide you through setup once it's open. You'll need:
    - `OpenAI API` key
    - `Picovoice API` key
    - `Spotify client ID`
    - `Spotify Client Secret`
    - `Your city`
    - `Your preferred Unit`  
    **All necessary steps are included in the app**.

---

### ⚠️ **QuickFix for known issue:**

If you encounter audio bitrate issues, follow these steps:

<details>
<summary>Click to expand!</summary>

1. **Open Audio MIDI Setup**
   - ***CMD + Space***, then type `Audio MIDI Setup`.

2. **Select Your Microphone**
   - Find and select your microphone in the left-hand pane.

3. **Change the Format**
   - With your microphone selected, choose `44100.0 Hz` and `2ch-24bit` from the `Format` dropdown menu on the bottom right.

4. **Apply the Changes**
   - Close the window; settings apply automatically.

5. **Restart Miles**
   - Quit and reopen Miles for the changes to take effect.
</details>

### Known Compatibility Issues

- **AirPods Limitation**:  
  AirPods and some Bluetooth headphones may not work well with Miles due to audio bitrate limitations. It's advisable to use a wired connection, Mac's built-in mic, or a high-quality Bluetooth microphone supporting at least 44100.0 Hz and 24-bit recording. This limitation stems from the Speech Recognition Library in Python, not from Miles itself.

---
