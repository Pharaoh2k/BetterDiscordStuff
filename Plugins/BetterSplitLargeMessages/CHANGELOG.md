# [BetterSplitLargeMessages](https://pharaoh2k.github.io/BetterDiscordStuff/?plugin=BetterSplitLargeMessages "BetterSplitLargeMessages") Changelog

### 1.0.9
- Fixed long messages being refused with "Your message is too long" after a Discord update instead of being split
- Long messages are now checked piece by piece, so changes to how Discord sets the length limit no longer stop splitting

### 1.0.8
- Added a link to star the repository on GitHub at the bottom of the changelog popup

### 1.0.7
- Update notices from Pharaoh2k's plugins are now combined into one "Plugin Updater" notification with an Update All button, like BetterDiscord's own addon updater, instead of one popup per plugin
- The built-in updater steps aside while Plugin Hub is enabled and manages the plugin, so updates arrive reviewed through the hub

### 1.0.6
- Fixed messages over the limit being blocked again after a Discord update, which now builds the 2,000 and 4,000 character limits into its code
- Fixed the Nitro upsell blocker no longer finding Discord's modals after the same update

### 1.0.5
- Fixed the update notification staying stuck on screen after clicking Update, Dismiss or its close button, working around a BetterDiscord bug

### 1.0.4
- Fixed Discord rejecting long messages with "Your message is too long" instead of the plugin splitting them

### 1.0.3
- Fixed split messages going over the character limit when a code block or spoiler carried across chunks
- Fixed the language tag being dropped when a message split right after a code block opened
- Fixed the auto-updater installing updates to the wrong location
- Refactored and improved code

### 1.0.2
- Improved updates manager reliability

### 1.0.1
- Improved update manager

### 1.0.0
- Initial public release
- Automatic message splitting for messages exceeding Discord's character limit
- Smart splitting algorithm (newlines, spaces, avoiding word breaks)
- Full markdown preservation across chunks (bold, italic, code blocks, spoilers, etc.)
- Auto-detection of server limits (2000 for regular users, 4000 for Nitro users)
- Configurable delay between chunks (2-10 seconds)
- Optional maximum chunks per message safety cap
- Slowmode support with configurable threshold
- Permission-aware slowmode bypass for users with MANAGE_MESSAGES or MANAGE_CHANNELS
- Hide Nitro upsell banners and modals
- Hard split mode option for exact character splitting
- Protection against splitting inside markdown links
- Rate limiting protection
- Comprehensive settings panel with live updates
- Built with modern BdApi (no deprecated dependencies)
