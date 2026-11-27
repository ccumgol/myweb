---
title: "copyBible — Import an e-Sword Bible Module"
date: 2026-11-27T09:00:00-05:00
url: "/en/copyBible/e-sword/"
aliases: ["/en/copybible/e-sword/"]
summary: "How to add a Bible module file in e-Sword format (.bbli, .bblx) to copyBible as a new translation, step by step with pictures."
showDate: false
showReadingTime: false
showTableOfContents: false
build:
  list: never
draft: false
---

[← copyBible home](/en/copyBible/) · [한국어](/copyBible/e-sword/)

You can add a Bible module file in e-Sword format (.bbli, .bblx) to copyBible as a new translation. This works in copyBible 1.1 or later on Mac and Windows.

> **Please do not import copyrighted translations** — copyrighted translations offered free in e-Sword are licensed by their publishers for use inside e-Sword. From copyBible 1.2.1, modules whose notice says they are used by permission or must not be reproduced are not imported (the update is going through store review now). Public-domain translations (such as the KJV) and modules you made yourself can still be imported.

The app comes with Korean 개역한글 and the KJV, whose copyrights have expired. Please add other translations **only if you clearly have the right to use them** — public-domain translations (such as the KJV), modules you made yourself, or translations whose publisher allows it. Copyrighted translations offered free in e-Sword may be licensed for use inside e-Sword only. copyBible does not unlock locked modules, and from 1.2.1 it does not import modules whose notice says they are used by permission or must not be reproduced.

## 1. Find the module file

**Mac (e-Sword X)** — Bible modules (.bbli) are in this folder.

```text
~/Library/Containers/net.e-sword.e-Sword-X/Data/Library/Application Support
```

**Windows (e-Sword)** — Bible modules (.bblx) are usually in this folder. If you installed e-Sword elsewhere, check **Options › Resource Settings** in e-Sword.

```text
C:\Program Files (x86)\e-Sword
```

## 2. Pick the module with Choose file…

Click the copyBible icon in the menu bar (the notification area on Windows) › **Settings** › **Translations**, then click **Choose file…**.

![The Translations tab of copyBible Settings, with the Choose file… button under Import a Bible file highlighted](esword-choose-en.webp)

- **Mac** — when the file dialog opens, press **⌘⇧G**, paste the path above and press Return. Select the .bbli file to add and click **Open**.
- **Windows** — paste the path above into the address bar at the top of the file dialog and press Enter. Select the .bblx file to add and click **Open**.

From 1.2.0, expanding **How to import an e-Sword module** on the same screen shows these steps with a Copy path button. The pictures show version 1.2.0.

## 3. It becomes a new translation

![The translation list with 'King James Version (kjv.bbli)', imported from e-Sword, added at the bottom and turned on](esword-done-en.webp)

- The module's name, abbreviation and copyright notice come along; Strong's numbers and footnote markers are left out.
- The new translation is turned on right away, shown side by side in the search window and copied together.
- Use **Rename** to change its name or **Remove** to delete it. The original module file is left untouched.

The pictures show the KJV module that comes with e-Sword X (public domain) actually being imported.

## If it does not work

- **Locked modules** — modules locked so that only e-Sword can open them cannot be imported.
- **Copyrighted translations** — modules whose notice says they are used by permission or must not be reproduced are not imported (from 1.2.1). Modules that still carry an old notice are blocked too, even if the text is now public domain — 개역한글 and the KJV are already built in.
- **Can't see the folder (Mac)** — the Library folder is hidden, so browsing to it is hard. Type the path with ⌘⇧G instead.
- For anything else, email us from the [support page](/copyBible/support/).

<small>e-Sword is a trademark of Rick Meyers. copyBible is not affiliated with e-Sword and is not made or endorsed by it.</small>

---

[copyBible home](/en/copyBible/) · [Support](/copyBible/support/) · [Privacy Policy](/copyBible/privacy/)
