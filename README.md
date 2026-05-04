<!-- Banner -->
<p align="center">
  <img src="https://cdn.discordapp.com/attachments/1451171093028012062/1500472648914964510/1777810926981.png?ex=69f88f8c&is=69f73e0c&hm=22d16a3621ec9ef5d2c505c8248fb306f853c6ae2c6f8c1b1f27c179f79550fe&" height="250">
</p>

<h1 align="center">🛡️ heart_Swift Security Bot</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inconsolata&weight=500&size=35&duration=4000&pause=300&color=F7F7F7&center=true&vCenter=true&multiline=true&repeat=false&width=1300&height=140&lines=All-in-One+Discord+Security+%26+Moderation+Bot%F0%9F%94%90;Created+by+Mouse+%C3%AAx+!+%7C+Heart'wired+Development" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge&logo=typescript"/>
  <img src="https://img.shields.io/badge/Node.js-≥18.0-green?style=for-the-badge&logo=nodedotjs"/>
  <img src="https://img.shields.io/badge/discord.js-14.26.4-5865F2?style=for-the-badge&logo=discord"/>
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge&logo=rocket"/>
  <img src="https://img.shields.io/badge/Platform-Windows%20|%20Mac%20|%20Linux%20|%20Termux-orange?style=for-the-badge&logo=linux"/>
</p>

<p align="center">
  <a href="https://discord.gg/fURsNuAMJr"><img src="https://img.shields.io/badge/Discord-Support_Server-5865F2?style=for-the-badge&logo=discord&logoColor=white"/></a>
  <a href="https://discord.com/oauth2/authorize?client_id=1434983751275778252&permissions=8&integration_type=0&scope=bot"><img src="https://img.shields.io/badge/Invite-Bot_to_your_Server-7289DA?style=for-the-badge&logo=discord&logoColor=white"/></a>
</p>

<hr>

<h2 align="center">✨ Features</h2>

<p align="center">
  <b>🛡️ Advanced Auto‑Mod | Anti‑Nuke | NSFW Detection | Vanity Protection | Quarantine System | AFK | Snipe</b>
</p>

<pre align="center">
⚡ Instant protection against spam, raids, invites, mass mentions & bad words
🔐 Anti‑Nuke quarantines mass deletions, bans, kicks, and webhook spam
🔞 NSFW content blocked via Discord's built‑in scanner — no false positives
👑 Vanity URL protection with auto‑restore and quarantine
🕵️ Snipe & Edit Snipe — undelete and track edited messages
🎯 Fully interactive help with buttons & dropdowns
🌍 Prefix & Slash commands with per‑server prefix
📋 Moderation: warn, mute, kick, ban, tempban, softban, purge, slowmode
🧩 AutoMod rule setup with one command
🌐 Cross‑platform, 24/7 operation ready
</pre>

<hr>

<h2 align="center">📥 Quick Setup</h2>

<details>
<summary><kbd>🔧 Step‑by‑Step Installation</kbd></summary>

```bash
# 1. Clone the repository (or download ZIP)
git clone https://github.com/your-username/heart-swift-security-bot.git
cd heart-swift-security-bot

# 2. Install dependencies
npm install

# 3. Rename .env.example to .env and fill in your credentials
# Windows:
ren .env.example .env
# Mac / Linux:
mv .env.example .env

# 4. Edit .env with your bot token, application ID, and a random secret
DISCORD_BOT_TOKEN=your_bot_token_here
DISCORD_APPLICATION_ID=your_application_id_here
SESSION_SECRET=any_random_string_here

# 5. Start the bot
npm start
```

</details>

<details>
<summary><kbd>🔐 Getting Your Bot Token & Application ID</kbd></summary>

1. Go to Discord Developer Portal
2. Click New Application (or select an existing one)
3. Under Bot, click Add Bot and then Copy Token — paste it into .env
4. The Application ID is in General Information — paste it into .env
5. Enable all required Privileged Gateway Intents (Presence, Server Members, Message Content)

</details>

<details>
<summary><kbd>📱 Termux (Android) Setup</kbd></summary>

```bash
# Update and install requirements
pkg update && pkg upgrade -y
pkg install nodejs git -y

# Clone and run
git clone https://github.com/your-username/heart-swift-security-bot.git
cd heart-swift-security-bot
npm install
# Edit .env with your tokens (use nano .env)
npm start
```

</details>

<hr>

<h2 align="center">⌨️ Commands</h2>

<p align="center"><b>Default prefix: <code>$</code> (per‑server customizable)</b></p>

<details>
<summary><kbd>🛠️ Moderation</kbd></summary>

Command Usage Description
warn $warn @user [reason] Issue a warning
mute $mute @user <duration> [reason] Timeout a member (e.g. 1h, 30m)
unmute $unmute @user Remove timeout
kick $kick @user [reason] Kick a member
ban $ban @user [reason] Permanently ban a member
softban $softban @user [reason] Ban + immediate unban to clear messages
tempban $tempban @user <duration> [reason] Temporarily ban
unban $unban <userID> Unban by ID
purge $purge <amount> Bulk‑delete 1–1000 messages
slowmode $slowmode [#channel] <seconds> Set channel slowmode (0 to disable)
block $block @user [reason] Block user from current channel
unblock $unblock @user Remove channel block
rolegive $rolegive @user @role Assign a role
roleremove $roleremove @user @role Remove a role
temprole $temprole @user @role <duration> Temporary role assignment
setquarantine $setquarantine @role Set the quarantine role
quarantine $quarantine @user [reason] Strip roles and assign quarantine role
unquarantine $unquarantine @user Restore previous roles

</details>

<details>
<summary><kbd>🔒 Security & Auto‑Mod</kbd></summary>

Command Usage Description
lockdown $lockdown [#channel] [reason] Deny Send Messages for @everyone
unlock $unlock [#channel] Revert channel lock
raid $raid Toggle anti‑raid mode (auto‑enabled on join spike)
setlog $setlog #channel Set a channel for moderation logs
setupautomod $setupautomod Register Discord’s AutoMod rules for keywords & mention spam
filter add $filter add <word> Add a word to the text filter (multi‑word comma separated)
filter remove $filter remove <word> Remove a word or all
filter list $filter list View all custom filtered words
unblind $unblind @user [#channel] Remove channel‑specific deny overwrites

</details>

<details>
<summary><kbd>⚔️ Anti‑Nuke</kbd></summary>

Command Usage Description
antinuke enable $antinuke enable Turn on auto‑quarantine for mass destructive actions
antinuke disable $antinuke disable Turn off anti‑nuke
antinuke $antinuke Show current status

Protected actions (thresholds in 10s window):

· 2+ channel deletes → quarantine
· 2+ role deletes → quarantine
· 2+ bans → quarantine
· 3+ kicks → quarantine
· 3+ webhook creates → quarantine
· Dangerous role assignment → instant quarantine of giver & receiver

</details>

<details>
<summary><kbd>👑 Whitelist</kbd></summary>

Command Usage Description
wl $wl @user Open interactive whitelist panel for a user (admin only)
whitelist list $whitelist list View all whitelisted users by category

Whitelist categories: Spam, Ping, Advertising, Everyone Ping, Vanity, Anti‑Nuke, NSFW, Role Give.

</details>

<details>
<summary><kbd>🌐 Vanity Protection</kbd></summary>

Command Usage Description
vp enable $vp enable Enable vanity URL monitoring & auto‑restore
vp disable $vp disable Disable monitoring

</details>

<details>
<summary><kbd>🕵️ Snipe, AFK & Utilities</kbd></summary>

Command Usage Description
snipe $snipe See the last deleted message (with navigation)
editsnipe $editsnipe See the last edited message
afk $afk [reason] Set AFK status; clears on your next message
avatar $avatar [@user] Show user’s avatar
banner $banner [@user] Show user’s profile banner
serverinfo $serverinfo Detailed server statistics
servericon $servericon Server icon in full resolution
status $status [@user] Online status & activities
ping $ping Bot latency
info $info Bot version, uptime, stats
setprefix $setprefix <new_prefix> Change prefix for the server
help $help [category] Interactive help menu

</details>

<blockquote>
💡 All commands also work as <b>Slash Commands</b> (<code>/help</code>, <code>/ban</code>, etc.) with the same options.
</blockquote>

<hr>

<h2 align="center">🛠️ How It Works</h2>

· Spam Detection: 5 messages in 5 seconds → 5‑min timeout
· Raid Mode: 10+ joins in 30 seconds → automatically locks the server
· Invite & Link Filter: Blocks unauthorized Discord invites and external links (5 violations → timeout)
· Mass Mention: 5+ pings in a message → blocked
· Caps Filter: ≥70% CAPS and ≥10 characters → message deleted
· @everyone Block: Prevents mass pings by non‑whitelisted users
· NSFW Shield: Uses Discord’s native explicit media flag; 3 strikes → softban
· Dangerous Role Assignment: Any admin/mod role given without permission → giver & receiver quarantined
· AutoMod Integration: One command enables keyword filter and mention spam rule

<hr>

<h2 align="center">🌍 Always‑Active Protections</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Anti--Spam-✔-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Anti--Raid-✔-red?style=flat-square"/>
  <img src="https://img.shields.io/badge/Invite_Filter-✔-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Link_Filter-✔-purple?style=flat-square"/>
  <img src="https://img.shields.io/badge/NSFW_Detection-✔-black?style=flat-square"/>
  <img src="https://img.shields.io/badge/Vanity_Protection-✔-green?style=flat-square"/>
  <img src="https://img.shields.io/badge/Anti--Nuke-✔-darkred?style=flat-square"/>
</p>

<hr>

<h2 align="center">☁️ 24/7 Hosting with PM2</h2>

```bash
npm install -g pm2
pm2 start npm --name "heart-swift" -- start
pm2 startup
pm2 save
```

<hr>

<h2 align="center">💬 Support & Community</h2>

<p align="center">
  <a href="https://discord.gg/fURsNuAMJr"><img src="https://img.shields.io/badge/Discord-Join_Support_Server-5865F2?style=for-the-badge&logo=discord&logoColor=white"/></a>
  <a href="https://discord.com/oauth2/authorize?client_id=1434983751275778252&permissions=8&integration_type=0&scope=bot"><img src="https://img.shields.io/badge/Invite-Get_the_Bot-7289DA?style=for-the-badge&logo=discord&logoColor=white"/></a>
</p>

<p align="center">For bug reports, suggestions, or just to say hi — join the server above!</p>

<hr>

<h2 align="center">👑 Credits</h2>

· Developer: Mouse êx !
· Organization: Heart'wired Development
· Library: discord.js v14
· Runtime: Node.js + TypeScript

<hr>

<p align="center">
  <sub>© Heart'wired Development — All rights reserved. Use responsibly and respect Discord's Terms of Service.</sub>
</p>