# rakko-retrobar

A theme for [RetroBar](https://github.com/dremin/RetroBar), "Windows Longhorn Aero (rakko)", with icon-only taskbar buttons, centered, soft pastel colors, and a preview window that shows the app icon and name.

![taskbar](rakko.png)

The Start button is a sleeping sea otter (`rakko_icon.png`). When you hover or click it, the otter wakes up with a fright.

<p align="center"><img src="https://64.media.tumblr.com/deee6a495e437707ee97fcee1c2075ee/6eabe8cd53a3e20b-06/s540x810/eff45cb1d2c0c1730f2dba64d474fb96de4cbb63.gifv" alt="divider"></p>

## What it does

- Open windows are narrow buttons with only the icon
- The group of open windows is centered
- The hover preview shows the app icon and name inside the frame (the white title tooltip is hidden)
- Hover is pink, the active window and pressed buttons are light blue, and a flashing window is a stronger blue
- The Start button otter makes a surprised face on hover and click

## How to install

1. Download `Windows Longhorn Aero (rakko).xaml` and `rakko_icon.png`
2. Put both in RetroBar's `Themes` folder, the one with the other themes, next to the `Resources` folder
3. Right click the taskbar, open Properties and change the theme to "Windows Longhorn Aero (rakko)"

They have to be in that folder because the theme uses the images that come with RetroBar, and `rakko_icon.png` has to be next to the .xaml file.

## Use your own Start button image

1. Make a PNG with 3 images stacked on top of each other, same size: normal, hover and pressed
2. Save it as `rakko_icon.png` (or change the `UriSource` of `StartButtonImage` in the .xaml file to your image)
3. In the `StartButton` style, change `Width` (66 by default) to the width you want
4. Switch to another theme and back to see the change

To go back to the original Longhorn Start button, use `../Resources/startlhaerobutton.png` as the `UriSource` and set `Width` to 78.

## Thanks to

RetroBar by dremin. This theme is based on its "Windows Longhorn Aero" theme and uses the same license, Apache 2.0 (see `LICENSE`).

The sleeping sea otter in `rakko_icon.png` is from a sticker pack of Japanese sea otters. The surprised sea otter is from the LINE sticker pack "小水獺君" (https://store.line.me/stickershop/product/1839638/zh-Hant). They are not mine and the Apache 2.0 license does not cover them: all rights belong to their original authors. If you are one of them and want it credited or removed, please open an issue. The rest of the images come from RetroBar and are not included here.
