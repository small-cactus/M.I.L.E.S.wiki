## 🚀 **Download and Install (Mac easy install)**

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
  ```
   cd ~/Miles-env/M.I.L.E.S/Miles-V2
  ```
   **Next, run:**
  ```
   chmod +x setup.sh
  ```
   **Finally, run:**
  ```
   ./setup.sh
  ```
9. **Config:**

  🥳 The app will guide you through setup once it's open. (You need an `OpenAI API` key, `Picovoice API` key, `Spotify client ID`, `Spotify Client Secret`, `Your city`, and `Your preferred Unit`.) **`All have steps in the app`**.
***
### ⚠️ **QuickFix for known issue:**
Right now, there is an issue where the audio bitrate has to be set to a certain value for Miles to listen to you. You most likely will not be affected, but if you get an error or a "Perpetual Listening for prompt" issue, then this is the fix:

1. **Open Audio MIDI Setup**
   - ***CMD + Space***, then type `Audio MIDI Setup`.

2. **Select Your Microphone**
   - In the left-hand pane, find and select the microphone you are using.

3. **Change the Format**
   - With your microphone selected, click on the dropdown menu for `Format` on the bottom right.
   - Choose `44100.0 Hz` and `2ch-24bit` as the format. This will set your microphone to a higher quality audio bitrate.

4. **Apply the Changes**
   - Close the Audio MIDI Setup window. The settings should apply automatically.

5. **Restart Miles**
   - Quit and reopen Miles for the changes to take effect.

### Known Compatibility Issues
- **AirPods Limitation**: Please note that AirPods and some other Bluetooth headphones may not work properly with Miles as they do not record in a high enough audio bitrate. It is recommended to use a wired connection, Mac Built in Mic, or a high-quality Bluetooth microphone that supports at least 44100.0 Hz and 24-bit audio recording. This is not an issue I can fix, I probably could, but it is an issue with the Speech Recognition Library in python, not Miles.