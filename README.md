<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Darona by TFI.tools: you don't work for your website, your website works for you." src="assets/banner-light.svg" width="100%">
</picture>

![by TFI.tools](https://img.shields.io/badge/by-TFI.tools-f9ae00?style=flat-square)
![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777bb4?style=flat-square)
![phones first](https://img.shields.io/badge/designed-phones%20first-2ea44f?style=flat-square)
![undo in one action](https://img.shields.io/badge/switch-undo%20in%20one%20action-0969da?style=flat-square)

**[I own a website →](#-i-own-a-website)** · **[I write PHP →](#-i-write-php)** · **[I run sites for clients →](#-i-run-sites-for-clients)** · **[Get the installer →](#-get-the-installer)**

</div>

---

## ⏱ The 10-second version

> Your old site is a house built from parts by 20 different builders.
> **Darona is one house, built by one hand, with a key that only you hold.**
> Move in when you're ready. Every room keeps its address. And if you miss the old place, the door back stays open.

---

## 🪞 Be honest. How many of these are you?

- [ ] I open my dashboard and **brace myself** for the red update badge.
- [ ] I stopped changing things, because **last time something broke** and I found out weeks later.
- [ ] I scroll **a little too fast** when I show my site on my phone.
- [ ] Someone said *"you should really back that up"*, and I nodded.
- [ ] My website is the one part of my business I'd **rather nobody looked at too closely**.

<details>
<summary><b>Ticked two or more? Tap here.</b></summary>

<br>

You're not careless. You're **outnumbered**.

In 2024, security researchers logged **7,966 new vulnerabilities** in the web's most popular plugin-based site
builder, and **96% of them were in plugins**: the extra parts, not the core
([Patchstack](https://patchstack.com/whitepaper/state-of-wordpress-security-in-2025/),
[Wordfence](https://www.wordfence.com/blog/2025/04/2024-annual-wordpress-security-report-by-wordfence/)).

Every plugin is a stranger with a key to your house. **Darona has no plugins.** One product, written as a whole,
tested as a whole, updated as a whole.

</details>

---

## 🌗 Two Mondays

| ⏰ | 😮‍💨 The Monday you know | 😌 The Monday with Darona |
|:--:|---|---|
| **08:55** | You open the dashboard and brace yourself. | You open your site. It's just *there*. Quick. Clean. |
| **11:00** | A client asks for the link. You hesitate. | You send it before they finish the sentence. |
| **14:00** | One sentence to change. You're scared of breaking the page. | You change it. It saves on the spot. You smile. |
| **17:30** | Did anyone actually fill in the form? | A new enquiry is waiting, laid out like a letter. |
| **22:00** | *Is my site safe tonight?* | You don't think about your website at all. |

> **That last cell is the product.**

---

## 🏡 I own a website

### No more bracing. No more guessing. No more apologising.

<table>
<tr>
<td width="33%" valign="top">

### 😌 Relief
**"Nothing is waiting for me."**

No update pile. No mystery warnings. Improvements arrive already checked, and if one ever misbehaves, your site
quietly steps back on its own.

</td>
<td width="33%" valign="top">

### ✨ Pride
**"I *want* people to see this."**

Fifteen hand-made looks, each one designed for the phone *and* for the big screen, in light and in dark.
Not a template. A presence.

</td>
<td width="33%" valign="top">

### 🔐 Peace
**"My door is locked."**

A sign-in door nobody can find, a second key only you carry, and a quiet watch that notices if anything changes.

</td>
</tr>
</table>

### Everything you've earned comes with you

You spent years earning your place in search results. **We don't ask you to give up a single page of it.**
Every article keeps its exact address. Old links still land. Your words, your photos, your menus: all carried over.

<details>
<summary><b>"But what if I don't like it?"</b></summary>

<br>

Then you don't switch. The new site is built **beside** the old one, and nobody sees it until *you* press
**Switch**. Changed your mind afterwards? **One action takes you back.**

You're not jumping. You're trying something on.

</details>

---

## 🧭 Your move, in five small wins

```
▰▱▱▱▱▱▱  ✓ You found Darona
▰▰▱▱▱▱▱  ✓ You're reading this        ← you're already 2 of 7 in
▰▰▰▱▱▱▱  3 · Upload one file           "That's it?"
▰▰▰▰▱▱▱  4 · See your site, reborn      "Oh… that's mine?"
▰▰▰▰▰▱▱  5 · Polish it your way         "I did that."
▰▰▰▰▰▰▱  6 · Show someone               "Look at this."
▰▰▰▰▰▰▰  7 · Press Switch               "Why didn't I do this sooner?"
```

```mermaid
flowchart LR
  A["📦 One file"] --> B["👀 Your preview<br/>(nobody else sees it)"]
  B --> C["✍️ Polish it<br/>your way"]
  C --> D{"Ready?"}
  D -- "Yes" --> E["🚀 Switch"]
  D -- "Not yet" --> C
  E --> F["😌 A quiet Monday"]
  E -. "changed your mind" .-> G["↩️ One action back"]
```

> The moment you press **Switch** is designed to feel like opening the curtains in a new home: light, quiet, yours.

---

## 💻 I write PHP

**Show, don't tell.** Here's the whole move:

```bash
# 1. drop the installer into the old site's folder, then either open it in the browser
#    (signed in as the old site's administrator) or run it:
php install-<id>.php run

# 2. look before you leap
php install-<id>.php status
php install-<id>.php report

# 3. go live, or go back
php install-<id>.php switch
php install-<id>.php rollback
```

<details>
<summary><b>What you'll find under the hood (the honest list)</b></summary>

<br>

| You care about | What's there |
|---|---|
| Modern PHP | PHP 8.2+ (8.3/8.4 recommended), typed, object-oriented, no framework lock-in |
| Hosting | ordinary cPanel-style hosting, MySQL or MariaDB; no special image libraries needed |
| Speed | each page ships only the styles it uses; the first-paint sheet is held under a 40 KB-per-device budget on every release |
| Safety | deny-by-default routing, a strict Content-Security-Policy with Trusted Types, two-step sign-in, a hidden sign-in address |
| Trust in updates | releases are signed with the owner's passkey; every release must pass automated gates (rule checks, full installs on MariaDB and MySQL 8, browser tests) or it doesn't ship |
| Integration | a versioned JSON API (v1) with an OpenAPI description and idempotent writes |
| Reach | 188 languages in the directory, right-to-left layouts, sitemaps for news, video, languages and catalogues |
| Privacy | consent built in: "Reject all" always offered, analytics off until the visitor agrees |

</details>

> **Craft is the marketing.** We'd rather you read the code than our adjectives.

---

## 🧩 I run sites for clients

### One release. Every site. Signed, tested, self-installing.

You know the Tuesday where you patch the same plugin on 30 sites, and one of them breaks? **Darona sites update
themselves** from one signed release that has already survived the test wall. If a site's health check fails, it
rolls itself back.

**You stop being a patch-applier. You become the person who makes clients' websites *good*.**

<details>
<summary><b>What your clients will feel</b></summary>

<br>

- Their site **opens instantly on the phone** they actually use.
- They can **change a sentence themselves**, and it saves without a reload.
- Their visitors meet a consent banner that is **fair**: Accept and Customise side by side, Reject all always there.
- And you get fewer 22:00 messages.

</details>

---

## 📦 Get the installer

| | |
|---|---|
| **File** | `install-a6d8290b5d097c2b9259db4ef9d3a21e.php` |
| **Release** | 2026.12.25.2 |
| **Size** | 9,060,999 bytes |
| **SHA-256** | `760ee2f6015703d3e67bf81ccc5b96d22d88320f1888da10cf424d9a15afe5f2` |

**[⬇ Download the installer](install-a6d8290b5d097c2b9259db4ef9d3a21e.php)** · then upload it into your old site's folder and open it in the browser, or run `php <file name> run`. Nothing your visitors see changes until you press **Switch**; going back is one action.

> 💛 **Keep the file name to yourself.** It's the key to your installer: it answers only over HTTPS and goes quiet
> 72 hours after upload.

---

## 🤝 Come build it with us

Darona was started by one person who believed websites should feel **calm, quick and yours**.
It gets better every time someone like you cares enough to say *"this could be better."*

- ⭐ **Star the repo** to bookmark it for the day you're ready. *(Most people star to say "thank you" or "I'll be
  back"; both are welcome here.)*
- 💬 **Open a discussion**: tell us about your site and what you wish it did.
- 🛠 **Send a change**: small, focused and kind. The creator reviews every one, and a "not this time" always comes
  with a thank-you and a reason.
- 📖 **The full marketing playbook** (emails, posts, words, the research behind this page): [MARKETING.md](MARKETING.md)
- 📣 **Built something with it?** Say *"Built with Darona by TFI.tools"*, and tell us: we'll gladly share your story.

---

<div align="center">

### Your website should be the part of your business you're proudest of.

**[See Darona →](https://tfi.tools/Darona)**

*No pressure. No countdown. The door is open whenever you are.*

</div>
