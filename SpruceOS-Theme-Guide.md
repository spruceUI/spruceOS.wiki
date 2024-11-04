Making themes for SpruceOS is simplier than you think, this guide will help you go through the theme making process in a step by step approach.

## Setup
Spruce themes are just folders. They're located in `/SDCARD/themes/`.
1. Go there and start by making a folder for your theme, name it however you like.
2. Inside your theme folder, create a `config.json` file, this will stores some metadata and information to customize your theme. 
### config.json
The first part is the general theme information (metadata), name, author and description
```json
{
    "name": "Theme Name",
    "author": "Your Name",
    "description": "Theme Description",
```
The next part is for the battery percentage text at the top right of the screen (next to the battery icon, you need to enable it in advanced settings). You can define color, font and size:
```json
    "batteryPercentage": {
        "color": "#HEXCOL",
        "font": "your-font.ttf",
        "size": 24
    },
```
This part is for the title text on top of the screen (like "apps", "settings", "games").  You can define color, font and size
```json
    "title": {
        "font": "your-font.ttf",
        "size": 31,
        "color": "#HEXCOL"
    },
```
This part is for the hint text on bottom of the screen ("A open" and "B back", only some themes like the default one have it).  You can define color, font and size
```json
    "hint": {
        "font": "your-font.ttf",
        "size": 21,
        "color": "#HEXCOL"
    },
```
This part is for the text on the bottom-right of the screen (the text that counts which element you selected, like in apps).  Eg. in a text like `7/10`, the text `7/` is `currentpage`  and `10` is `total`. You can define color, font and size
```json
    "currentpage": {
        "font": "your-font.ttf",
        "size": 33,
        "color": "#HEXCOL"
    },
    "total": {
        "font": "your-font.ttf",
        "size": 32,
        "color": "#HEXCOL"
    },
```

(TODO)

```json
    "grid": {
        "font": "your-font.ttf",
        "grid1x4": 24,
        "grid3x4": 24,
        "color": "#HEXCOL",
        "selectedcolor": "#HEXCOL"
    },
    "list": {
        "font": "your-font.ttf",
        "size": 24,
        "color": "#HEXCOL",
        "selectedcolor": "#HEXCOL"
    }
}
```