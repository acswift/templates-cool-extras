Why is this repo called `templates-cool-extras`?

> As a reminder that templates go in the `cool extras` folder of the Illustrator application.

<br>

![Pwika: SVG-based websites built in Adobe Illustrator](images/github_banner.png "Pwika: SVG-based websites built in Adobe Illustrator")

# Illustrator Templates

First, **stare at this text for as long as it takes** to burn it into your retinas:

![](images/templates-text.jpg)

*When you can't unsee it, continue reading…*

---

Illustrator templates are for creating business cards, video titles, a flyer — right?

**WRONG.**

Illustrator templates are great because they unlock **extra preferences**:

- text styles
- graphic styles
- swatch collections
- workspace background color
- custom guides & guide colors
- frequently-used artwork
- helpful notes or reminders
- ruler origin (0, 0 point)
- layer names and colors
- grid settings

You *can* use templates for preset document dimensions, but the real benefit is getting *everything else* set up right.

**What's a Template?**

> It's just an Illustrator file renamed from `.ai` to `.ait`

---
## Table of Contents:**

- [Intro](#illustrator-templates)
- [Download Templates](#download-these-templates)
- [Link This Repository](#link-this-repository)
- [Creating Your Own Template](#creating-a-templates)

Separate pages with more detailed information:
- [Workspace Background Color](background-color.md)
- [Better Swatches](swatches.md)
- [Document Profiles](document-profiles.md)

---
## Download These Templates

The easiest way to install these templates is just to download them and either:
1. and move them to the right folder
2. replace the old templates folder with the downloaded folder

To download, click [here](https://github.com/acswift/templates-cool-extras/archive/refs/heads/main.zip)

Templates are kept in the Adobe Illustrator program folder with your applications, in a folder called `cool-extras` then in a language specific folder:
```
Adobe Illustrator 2027/
└── Cool Extras/
    └── en_US/ (depending on your system)
        └── Templates/
```
You can either put things in the `Templates` folder or replace the entire folder.

An administrator password will be required.

## Link this Repository

There are three ways to install:
1. copy the templates found here to the existing templates folder
2. replacing the existing templates folder with this repository
3. storing this folder on your computer and creating a symlink to replace the existing templates folder

> Instalation instructions, how to download a repo, copy files to correct folder

Before continuing, rename the existing templates so you can get them back if needed:

Navigate to:
```
Adobe Illustrator 2027/
└── Cool Extras/
    └── en_US/ (depending on your system)
        └── Templates/
```

<details><summary>Copying Templates to the Existing Folder…</summary><br>
</details>

<details><summary>Replacing the Existing Templates Folder…e</summary><br>
</details>

<details><summary>A Symlink to this Repository</summary><br>
</details>

——— rename `Templates` to `Templates Backup`

**Copying the entire repository**

**Drag the real folder there while holding option**, which makes a copy instead of moving it.

Illustrator then sees an ordinary folder, just as it does through your symlink. The Finder may ask for an admin password, since it's inside `/Applications`.

The README instructions could be as short as this:

1. on GitHub, click **Code > Download ZIP**, then double-click the file to unzip it
2. in the Finder, open `/Applications/Adobe Illustrator 2026/Cool Extras.localized/en_US/Templates`
3. hold **option** and drag the unzipped folder into it
4. restart Illustrator, then choose **File > New from Template…**

The `en_US` part changes with Illustrator's language, so tell people to look for their own language's folder.

The catch is that a copy doesn't update itself when the repo changes. That matters to you, because you edit these templates and use them every day, so keep your symlink. Someone who just wants the templates can download them again.

You could put the copy method first in the README, and the symlink below it as an option for people who use git and want updates with `git pull`. That's a common way to lay out install instructions: the easy way for everybody, then the one for developers.

**Installing with a symlink** (you want to get updates as the repo is updated)
```
sudo ls
```
```
sudo mv /Applications/Adobe\ Illustrator\ 2023/Cool\ Extras.localized/en_US/Templates /Applications/Adobe\ Illustrator\ 2023/Cool\ Extras.localized/en_US/Templates-Prev
sudo mv /Applications/Adobe\ Illustrator\ 2024/Cool\ Extras.localized/en_US/Templates /Applications/Adobe\ Illustrator\ 2024/Cool\ Extras.localized/en_US/Templates-Prev
sudo rm -rf /Applications/Adobe\ Illustrator\ 2023/Cool\ Extras.localized/en_US/Templates
sudo rm -rf /Applications/Adobe\ Illustrator\ 2024/Cool\ Extras.localized/en_US/Templates
```
Symlink the new folder:
```
repo="Library/Mobile Documents/com~apple~CloudDocs/Repositories/templates-cool-extras"
sudo ln -s ~/"$repo" /Applications/Adobe\ Illustrator\ 2023/Cool\ Extras.localized/en_US/Templates
sudo ln -s ~/"$repo" /Applications/Adobe\ Illustrator\ 2024/Cool\ Extras.localized/en_US/Templates
```

---
## Unlock More Preferences

> **TLDR:** many of Illustrator's user preferences are set **per-document**.
>
> By using **New from Template…** rather than **New…** you can make them persistent:
>
> - position of 0,0 ruler coordinates
> - [swatch choices](../210717-swatches-instead-of-colors/)
> - [document background color](../210719-a-nicer-background-color/)
> - paragraph and character style presets
> - much more


**Illustrator has lots of useful preferences *outside* of the main Preferences pane.**

Unfortunately, they are **per-document preferences** that can't be set globally. And, the defaults are often pretty useless.

Except for a few masochists that spend ten minutes setting up each new document, **almost nobody benefits** from customizing these settings:

- moving the 0,0 ruler coordinates
- [swatch choices](../210717-swatches-instead-of-colors/)
- [document background color](../210719-a-nicer-background-color/)
- paragraph and character style presets
- layer names and colors
- initial document size
- more useful guides
- grid settings

Customizing these settings can **vastly improve the experience of using Adobe Illustrator**, but doing it each time you create a document isn't feasible.

Luckily, there’s an easy way to make these settings persistent.

---
## Template Documents

The secret is to create **template documents** with everything configured in advance.

**All the settings mentioned above are preserved**, and you can easily create a few different sizes for recurring types of projects.

My templates include:

- A4 · 210x297 mm
- HD · 1920x1080 px
- Letter · 8.5x11"
- Logo · 500x500 px
- Various Pwika templates

Each template has custom guides, background color, swatch choices, layer names and colors, and ruler coordinates.

---
## Using a Template

> File › New From Template
> cmd-shift-N

Creating a new document from a template is just as simple as creating a new document:

- File › **New from Template…**
- **cmd-shift-N**

It took me a few weeks to consistently remember to type cmd-shift-N instead of cmd-N, but now it's been years since I've typed cmd-N in Illustrator.

Every time I sit down to work, all my settings are exactly the way I want them – it's fast and elegant.

---
## Creating A Template

Creating a template is trivially easy:

1.  Create a document, **customize the settings listed above** and save it
2.  Change the .ai extension to **.ait**
3.  Move it to **Cool Extras › Templates**:

![](images/templates_columns.jpg)

From now on, the new template will be available when you type **cmd-shift-N**.

**Tip:** the template doesn't have to be an empty document. I often include logos, notes or other elements that I need on a regular basis.

<https://www.youtube.com/watch?v=-nRfJ0_cdZQ>

---
---
