## check table of contents links

---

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
- [swatch collections](swatches.md)
- [document background color](background-color)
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
## Table of Contents

- [Intro](#illustrator-templates)
- [Download Templates](#download-these-templates)
- [Link This Repository](#link-this-repository)
- [Included Templates](#included-templates)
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

**[Click here](https://github.com/acswift/templates-cool-extras/archive/refs/heads/main.zip) to download these templates.**

Templates are kept in the **Adobe Illustrator program folder** with your applications.

They're in a subfolder called `cool-extras` then in a language specific folder:
```
Adobe Illustrator 2027/
└── Cool Extras/
    └── en_US/ (depending on your system)
        └── Templates/
```
You can either add templates to the existing `Templates` folder or replace the entire folder.

An administrator password will be required.

## Link this Repository

If you're used to Github and you want to get updates as they appear, you can clone this repository and make it available to Illustrator with a **symlink**.

```bash
# clone this repository wherever you keep your projects
cd ~/Repositories
git clone https://github.com/acswift/templates-cool-extras.git

# change 2027 and en_US to match your version and language of Illustrator
templates="/Applications/Adobe Illustrator 2027/Cool Extras.localized/en_US/Templates"

# keep the original templates, then link this repository in their place
sudo mv "$templates" "$templates-backup"
sudo ln -s "$PWD/templates-cool-extras" "$templates"
```

You'll need to restart Illustrator to access the new templates.

---
## Included Templates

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
## Creating A Template

Creating a template is trivially easy:

1.  Create a document, **customize the settings listed above** and save it
2.  Change the .ai extension to **.ait**
3.  Move it to **Cool Extras › Templates**:

![](images/templates_columns.jpg)

From now on, the new template will be available when you type **cmd-shift-N**.

**Tip:** the template doesn't have to be an empty document. I often include logos, notes or other elements that I need on a regular basis.

<https://www.youtube.com/watch?v=-nRfJ0_cdZQ>
