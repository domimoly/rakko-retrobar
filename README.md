# rakko-retrobar

*rakko (ラッコ) means sea otter in Japanese.*

A theme for [RetroBar](https://github.com/dremin/RetroBar), "Windows Longhorn Aero (rakko)", with icon-only taskbar buttons, centered, and a preview window that shows the app icon and name.

![taskbar](rakko.png)

I use my own image on the Start button, but the theme in this repo has the original Longhorn Start button.

<p align="center"><img src="https://64.media.tumblr.com/deee6a495e437707ee97fcee1c2075ee/6eabe8cd53a3e20b-06/s540x810/eff45cb1d2c0c1730f2dba64d474fb96de4cbb63.gifv" alt="divider"></p>

## What it does

- Open windows are narrow buttons with only the icon
- The group of open windows is centered
- The hover preview shows the app icon and name inside the frame (the white title tooltip is hidden)

## How to install

1. Download `Windows Longhorn Aero (rakko).xaml`
2. Put it in RetroBar's `Themes` folder, the one with the other themes, next to the `Resources` folder
3. Right click the taskbar, open Properties and change the theme to "Windows Longhorn Aero (rakko)"

It has to be in that folder because it uses the images that come with RetroBar.

## Use your own Start button image

1. Make a PNG with 3 images stacked on top of each other, same size: normal, hover and pressed
2. In the .xaml file, change the `UriSource` of `StartButtonImage` to your image
3. In the `StartButton` style, change `Width` (78 by default) to the width you want
4. Switch to another theme and back to see the change

## Thanks to

RetroBar by dremin. This theme is based on its "Windows Longhorn Aero" theme and uses the same license, Apache 2.0 (see `LICENSE`). The images are from RetroBar and are not included here.
