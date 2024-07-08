# Introduction

Welcome to the CraftLink wiki, the wiki for my first mod project.

Although the mod includes a built-in help window and explicit configurations, as well as overall just being a simple mod, I felt like I should include a wiki, as I myself have felt frustrated due to mods not having these.

So, here we go!

## Key bindings

First of all, the mod adds two key bindings, [B] to open the (B)rowser, and [Backspace] to open the Search Bar ([Backspace] was chosen because it's a convenient key and easily accessible on the keyboard). The shortcuts inside the browser window are, currently, hardcoded and unchangeable (not a big deal anyways because it doesn't interfere with other keys, but if it causes issues I'll work on it)

## The Browser window

This is the first and main screen that the mod adds. It includes the browser viewport, and initially it will be the only thing you see, to maintain simplicity and minimalism.
### Keyboard shortcuts
* **If activated in the config**, pressing [Control] will reveal the main shortcuts.
* **If activated in the config**, a "Loading..." text will be displayed on the top left corner of the screen when the browser is loading a page.
* You can zoom in and out with [Control + Scroll]. This **keeps resolution** and **amplifies the elements** on the page (if zooming in). The default zoom level is 0. It can be negative (for zooming out) or positive (for zooming in).
* You can also _scale_ the viewport with [Control + Up Arrow] and [Control + Down Arrow]. This will **change resolution** and **amplify the elements** on the page (if increasing the scale factor). The default scale factor is 100%, and it is configurable (1.0 in the config). Note: I know that scaling up should increase resolution, but it decreases it, because the name stems from the effect it has on the elements in the viewport. Doesn't make sense at first, but when you're using it it's more intuitive.
> Overall, I recommend zooming and not scaling. But if there are cases where it could be useful, it's there.
* Pressing [Control + H] will return to the (H)ome page (This page is configurable).
* Pressing [Control + R] will (R)refresh the page.
* Pressing [Control + Space] will open the Search Bar inside the browser window (only difference between the two search bars is the background). More on the Search Bar on the next section.
* Pressing [Control + S] will open the configuration screen. Basically, (S)settings. You can also use ModMenu - CraftLink has built-in support.
* Pressing [Control + Shift] will hide the browser viewport and show a window will the controls. This is the help window.
* Pressing [Control + Shift + S] will take the current URL on the browser and search it on the set search engine - by default Google (which is configurable).

## The Search Bar

The Search Bar, definitely not inspired by Mac's Spotlight or Powertoys Run, is a convenient way to quickly search anything or open a URL.
* After opening it you can immediately start typing.
* Hitting enter will search what you typed on the set search engine (again, this is configurable.)
* If you type the "greater than" sign (">") at the **beginning** of your search, CraftLink will instead treat your query as a URL. This means if you type "www.google.com" it will do [this](https://www.google.com/search?q=www.google.com) and if you type ">www.google.com" it will do [this](www.google.com).

## Other features

* Clicking a link in chat will immediately open it on the browser.
* CraftLink has ModMenu support.
* The default search engines are Google, Bing, Yahoo, DuckDuckGo, Ecosia, and Ask. Why these? Well, I searched "top search engines".
* If for some reason the one you want isn't there, or you want a custom home page, this is configurable.
* The mod includes an easter egg on the config screen. :)

### Technical information

* The browser window is made possible my the amazing [MCEF](https://github.com/montoyo/mcef) mod.
* The UI is mostly powered by the amazing [owo-lib](https://github.com/wisp-forest/owo-lib) mod and regular custom vanilla/fabric UI.
* The config is powered by the amazing [MidnightLib](https://github.com/TeamMidnightDust/MidnightLib) mod.
* (Very technical information) Yes, they're all amazing.
* The mod logic is made by me (I had to make _something_)

