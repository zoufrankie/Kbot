# Karuta Discord Grabber Bot 🤖🃏

An automated Python bot designed for farming Karuta cards on Discord. It uses computer vision (OpenCV) to detect card drops and automatically claims them using a rotating account system.

## ✨ Features
* **Multi-Account Support:** Manages 4 Discord windows simultaneously (split into quadrants across a monitor).
* **Rotating Droppers:** Cycles the `k!d` drop command sequentially between all 4 windows to avoid rate limits.
* **Smart Grabbing:** The dropper claims Card 1, and the other two random accounts claim Card 2 and Card 3.
* **Direct Window Targeting:** Instead of guessing coordinates, the bot crops the screen and looks specifically inside the target window for the reaction emoji, ensuring it never misses due to chat shifting.
* **Anti-Detection Delays:** Includes randomized 1-second delays between clicks, double-clicking (with a 1-second interval), and human-like typing delays.
* **Debug Overlay:** A built-in visual GUI to verify that the bot is scanning the correct quadrants and clicking the right text boxes.
* **Auto-Recovery:** Re-scans for the reaction immediately before clicking to account for Discord chat scrolling.

## 🛠️ Prerequisites

You will need Python 3.8+ installed. Install the required libraries via your terminal:

```bash
pip install opencv-python numpy mss pyautogui
```
## 📂 Required Files
To run the bot, you need to place three template images in your Downloads folder (or in the same folder as the script).

reaction1.png

reaction2.png

reaction3.png

How to get these images:

Open Discord and find a Karuta drop.

Use the Windows Snipping Tool (or Win + Shift + S) to take a tight, clean screenshot of the three different reaction emojis on the cards.

Crop them very tightly (just the emoji, no background).

Save them exactly as reaction1.png, reaction2.png, and reaction3.png.

## 🚀 How to Use
1. Monitor Setup
For the bot to work perfectly, your Discord windows must be arranged in a 2x2 grid on the target monitor.

Top-Left (Window 0)

Top-Right (Window 1)

Bottom-Left (Window 2)

Bottom-Right (Window 3)

2. Run the Script
Run the main Python file:

bash
python grabber.py
A window called Debug Overlay will pop up. Use this to confirm that the 4 green quadrants align with your Discord windows, and the 4 red crosshairs are pointing exactly at your chat input boxes (where the bot will type k!d).

3. Adjusting Settings
At the top of the script, you can change the following settings:

Setting	Description
MONITOR_INDEX	Set to 1 for your primary (left) monitor, or 2 for your secondary (right) monitor.
TEXT_BOX_Y_OFFSET	If the red crosshairs are clicking too high or low, increase or decrease this number (e.g., 80, 100).
TEST_MODE	Set to True to make the bot wait only 5 seconds between drops instead of the standard ~10 minutes.
TEST_CLICK_MODE	Set to True to test clicking reaction2 and reaction3. It skips the drop command and waits, letting you manually spawn cards to test the clicking accuracy.
## 🕒 Bot Cycle Explanation
Waits between 9 minutes 50 seconds and 10 minutes (randomized).

The current "Dropper" account types k!d and presses Enter.

Waits 5 seconds for the cards to render on the screen.

Sequential Grabbing:

The bot finds Card 1, double-clicks it, and waits 3 seconds.

The bot finds Card 2, double-clicks it, and waits 3 seconds.

The bot finds Card 3, double-clicks it.

The "Dropper" role rotates to the next window, and the cycle repeats.

## ⚠️ Disclaimer 
This script is for educational purposes. Automating user actions on Discord (self-botting) violates Discord's Terms of Service. Using this bot may result in your accounts being flagged, rate-limited, or banned. Use at your own risk.
