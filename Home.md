# **Alt Checker Wiki**

## **Overview**
**Alt Checker** is a Minecraft mod that helps players identify alternate accounts (alts) by analyzing in-game behavior. It utilizes the **Polsu API** to check for linked accounts through a combination of quickbuy and hotbar setups, providing a quick and efficient way to spot potential alts.

## **Table of Contents**
1. [Features](https://github.com/Xylo4388/acm/wiki/_new#features)
2. [Installation](https://github.com/Xylo4388/acm/wiki/_new#installation)
3. [Commands](https://github.com/Xylo4388/acm/wiki/_new#commands)
4. [Usage](https://github.com/Xylo4388/acm/wiki/_new#usage)
5. [How It Works](https://github.com/Xylo4388/acm/wiki/_new#how-it-works)
6. [Why Use Alt Checker?](https://github.com/Xylo4388/acm/wiki/_new#why-use-alt-checker)
7. [Roadmap](https://github.com/Xylo4388/acm/wiki/_new#%EF%B8%8F-roadmap)
8. [Credits](https://github.com/Xylo4388/acm/wiki/_new#credits)

---

## **Features**
- **Accurate Alt Detection:**  
  Detects potential alternate accounts by comparing quickbuy and hotbar setups using the **Polsu API**.
  
- **Easy-to-Use Commands:**  
  The `/altcheck` command makes it simple to detect alts. You can check a player, set an API key, or view the current API key.

- **Asynchronous Processing:**  
  Checks are run in a separate thread, ensuring no lag or interruption during gameplay.

- **Seamless Integration with Polsu API:**  
  Uses Polsu API to fetch reliable alt data for identifying linked accounts.

---

## **Installation**

1. **Download the Alt Checker Mod** from the [official source](https://modrinth.com/mod/acm).
2. Place the downloaded `.jar` file in your Minecraft mods folder (`.minecraft/mods`).
3. Ensure you are running Minecraft with Forge for 1.8.9.
4. Launch Minecraft, and the mod will be ready to use!

---

## **Commands**

Alt Checker introduces the following commands for detecting alternate accounts:

- `/altcheck <username>`  
  Check for alternate accounts associated with a specific player.

- `/altcheck apikey <api-key>`  
  Set or update your Polsu API key for the mod.

- `/altcheck viewkey`  
  Display the current API key being used for alt checks.

---

## **Usage**

### How to Check for Alts:

1. Open the Minecraft chat window.
2. Type the command to check for alts:  
   ```
   /altcheck <username>
   ```
   Replace `<username>` with the player's name you want to check.
3. The mod will fetch data from the **Polsu API**, comparing the player's quickbuy and hotbar setups for linked accounts.
4. Results will be displayed in the chat, showing any matching accounts.

### Setting the API Key:

1. To set or update the Polsu API key, type:  
   ```
   /altcheck apikey <your-api-key>
   ```
   Replace `<your-api-key>` with your actual API key.
   
2. To view the current API key, type:  
   ```
   /altcheck viewkey
   ```

---

## **How It Works**

- When you run the `/altcheck` command, the mod queries the **Polsu API** with the provided username.
- It retrieves detailed information on quickbuy and hotbar setups associated with the username.
- If the same username appears in both lists, the mod flags it as a potential alternate account.
- The results are shown directly in the chat, helping players and moderators spot alts quickly.

---

## **Why Use Alt Checker?**

Alt Checker is useful for:
- **Competitive Players:** Quickly detect if an opponent is using alternate accounts for unfair advantages.
- **Moderators:** Monitor suspicious accounts and identify cheaters in your community.
- **Community Members:** Prevent known cheaters or suspicious players from entering your lobbies.

---

## [🛣️](https://emojipedia.org/motorway) **Roadmap**

- **Better Alt Detection:**
Add feature to check for Skins and Name History
- **GUI Config:**
Add a GUI to configure api keys, ontop of the command

---

## **Credits**

- **Polsu API:** This mod relies on the **Polsu API** to fetch accurate alt data. We thank Polsu for their support and for providing the API that powers Alt Checker.
