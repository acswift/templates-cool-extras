
> Why is this repo called `templates-cool-extras`?

To remind you that templates are stored in the `cool extras` folder in your Illustrator application.

![Pwika: SVG-based websites built in Adobe Illustrator](images/github_banner.png "Pwika: SVG-based websites built in Adobe Illustrator")

# Illustrator Templates

First, **stare at this text for as long as it takes** to burn it into your retinas:

![](images/templates-text.jpg)

Can't unsee it? We can continue…

---

Illustrator templates are great for creating business cards, video titles, a flyer — right?

WRONG. You can EASILY change the dimensions of a file.

Illustrator templates are GREAT because they unlock EXTRA PREFERENCES:

- text styles
- graphic styles
- swatch collections
- document background color
- guides and guide colors
- frequently-used artwork
- notes or instructions
- ruler origin (0, 0 point)
- layer names and colors
- initial document size
- more useful guides
- grid settings

You *can* use templates to get preset document dimensions, but the real benefit is getting everything *else* set up right.

---
## Sections of this Page

- Intro
- Using a Template
- Using these Templates
- Create Your Own Template
- Document Background Color
- Nicer Swatches

---
## What's a Template?

It's just an Illustrator file with the extension changed from `.ai` to `.ait`.

---
*[Skip to installation](#installation) if you don't want to read all my exciting prose*

## Using these Templates

There are three ways to install:
1. copy the templates found here to the existing templates folder
2. copy this entire repository to the `cool extras` folder
3. create a symlink from this repository to the `cool extras` folder

> Instalation instructions, how to download a repo, copy files to correct folder

Before continuing, rename the existing templates so you can get them back if needed:

Navigate to:
```
Adobe Illustrator Folder
— Cool Extras
—— en_US (or whatever your language is)
——— rename `Templates` to `Templates Backup`
```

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
## A Nicer Background Color

excerpt: "By default, Illustrator draws a <b>harsh white background</Nb> behind each artboard.\n\n<p>For a much nicer experience, enable the <b>Transparency Grid</b> and set the two colors to be the same."

> **TLDR:** by default, Illustrator provides a **harsh white background** for each file. For a much nicer experience:
>
> - enable the **Transparency Grid** (cmd-shift-D)
> - set the two Transparency Grid colors **to be the same** (cmd-option-P)
>
> By [saving an empty file as a template](../210718-new-from-template/), files will default to the the new color.

By default, Illustrator provides a **white background** for your artwork:

![](images/trans_grid_white_bg-1.jpg)

There are two reasons why this is not optimal:

- any elements of the design that are white are invisible
- working on a bright white background makes it difficult to accurately perceive the colors in the design

**The great masters knew this** — scratch any important painting and you'll see that it was painted on a colored background.

We're going to change the white background to this:

![](images/trans_grid_gray_bg-1.jpg)

---
#### The Transparency Grid

You can turn on the transparency grid by typing **cmd-shift-D**, or by looking under the menu **View › Show Transparency Grid**. Remember that command — you'll be using it a lot!

Here's what it looks like when we turn it on:

![](images/trans_grid_default_grid-1.jpg)

The default colors are unusable, but we're going to fix that.

---
#### Document Setup

In the **Control Bar** (Window › Control), click on **Document Setup** (or type cmd-option-P):

![](images/trans_grid_setup_button-1.jpg)

This will launch the following panel:

![](images/trans_grid_setup_panel-1.jpg)

We're going to **change the color** of the white and gray boxes in the above image.

The key is to **set them both to the same color**; this will be our new background.

Just click on one of them:

![](images/trans_grid_crayon_picker-1.jpg)

Use the crayon picker, and set both rectangles to **Iron** color (which matches the Illustrator interface nicely).

After clicking **OK**, here is what the document will look like:

![](images/trans_grid_gray_bg-1.jpg)

It's a much nicer working environment, and depending on the project, it might even be necessary.

* * *

**Tip 1**: type **cmd-shift-H** to hide the black line around the artwork while you're working and it's even nicer (or menu **View › Hide Artboards**).

**Tip 2**: [save a template](../210718-new-from-template/) with this setting and you'll never have to change it again.

---
### Use Swatches Instead of the Color Panel

> **TLDR:** Illustrator's default swatches aren't very good. By using a carefully conceived set of **custom** **swatches**, we can **replace the Color Panel** and increase our creativity.
>
> These swatches provide **a complete spectrum** and permit changing the colors of an object **without making it brighter or darker**.

A lot of time in Illustrator is spent in **attributing colors** to artwork.

Here's the default **Color Panel**:

![](images/swatches_default_picker.jpg)

I had always used **the spectrum** at the bottom to choose basic colors for a new project.

There is a problem with this technique: **it's incredibly imprecise** — y**ou can't pick the same color twice.** Each pixel of the spectrum is a different color than the others.

I might pick a nice dark blue for one element of my design, and then want to reuse it elsewhere, in the same or a different tint.

The eyedropper works to match the color, but **what about other shades?**

I could try click above or below the pixel on the spectrum that I clicked the first time, but the chances of getting the same hue are essentially zero.

#### A Spectrum Made of Swatches

I decided to **replicate the spectrum panel in swatches**. That way I could have the benefits of a wide choice of colors, but I could more easily pick the colors I wanted.

These are the default swatches offered by Illustrator:

![](images/swatches_default_swatches.jpg)

It looks like the Illustrator team wanted to please everybody – there are at least a couple of swatches for any project you could imagine.

But, it's chaotic and it's not for me. I want a bunch of bright colors that **encourage my creativity**.

So I created **custom swatches** to replace the spectrum panel:

![](images/swatches_small_horizontal.jpg)

It worked well, but after a few days it started to feel limited. There just weren't enough choices, and as we'll see below, many of the basic RGB colors weren't present.

* * *

I've been trying to get away from using the [eleven basic colors](https://thelandofcolor.com/11-basic-color-names/) for everything:

- black, white and gray
- red, yellow and orange
- green, blue and purple
- brown and pink

At the same time, I need to be able to use them when appropriate.

---
#### How Many Hues?

Adobe's spectrum is comprised of 360 hues, and the common RGB colors are all **multiples of 30**:

- 0 · red
- 30 · orange
- 60 · yellow
- 120 · green
- 180 · cyan
- 240 · blue
- 300 · magenta

The spectrum swatches above have 15 columns, which worked out to 24° per hue — of the common RGB colors, **only 0:red, 120:green and 240:blue were present**.

I wanted to add more colors, but how many hue choices would be appropriate?

I decided to use **24 different hues**: one for every 15° (24x15=360).

---
#### Fitting More Swatches

I wanted the swatches panel to look good at its default width, so I couldn't add nine columns.

I decided to **rotate the spectrum**:

![](images/swatches_90_degrees-1.jpg)

Using larger swatches (**Medium Thumbnail View** in the Swatches hamburger menu) gave me a good choice of tints, and let me use as many rows as I wanted.

This palette worked great and I could have stopped here.

---
#### We Can Do Better

After using the above swatches for a few days, an issue that had always bothered me in the background started to crystalize.

**Different hues differ greatly in brightness.** If I make a grayscale version of the above image, it's obvious:

![](images/swatches_90_bw-1.jpg)

**The blues are much darker than the cyans**, for example, and the reds than the oranges.

Let's say I'm working on a simple document, and I'm trying to choose a headline color:

![](images/swatches_text.jpg)

It would be nice to choose the appropriate brightness then experiment with different hues.

Unfortunately, since the brightness changes as I go down the swatches, I have to zigzag back and forth to find the right hue. [Smallest violin](https://www.urbandictionary.com/define.php?term=World%27s%20Smallest%20Violin), right?

What if I created a set of swatches with the same color variations, but while maintaining **uniform brightness in each column?**

A single column of swatches should all have the **same brightness**.

This is what I came up with:

![](images/swatches_perfect_gray.jpg)

Although the brightness is mathematically perfect, **some swatches look wrong** — red, yellow and blue clash with their neighboring swatches.

---
#### Manual Tweaking

To create the final swatches, I just modified the swatches that were obviously out of place. Here's what I settled on:

![](images/swatches_final.jpg)

I've been using these swatches for about a year and it's been great.

If you'd like to **try them yourself**, you [download them here](http://store.svija.com/swatches).

* * *

**Tip**: [save a template](../210718-new-from-template/) with these swatches and you’ll never have to load them again.

