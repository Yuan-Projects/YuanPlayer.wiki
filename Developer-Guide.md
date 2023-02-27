## Before we start

YuanPlayer is designed to be a flexible, extensible web audio player. Unlike many others in the market, which can not be easy to compose your own themes for the player, YuanPlayer is powerful enough to be used as a base player, then you can create many themes as you like!

To make it flexible for extension, the architecture was designed as following:

![](https://lucid.app/publicSegments/view/7fb21ef3-7763-4791-ae43-3e68e8040c83/image.png)

If you just want to use the basic player without the GUI, you can only include the core into your projects. However, in most cases you might also want to use a theme so you can save precious time.

There are a few theme available:

- [yuanplayer-theme-yuan](https://www.npmjs.com/package/yuanplayer-theme-yuan)
- [yuanplayer-theme-bluemonday](https://www.npmjs.com/package/yuanplayer-theme-bluemonday)

## Installation

There are several ways to use YuanPlayer in your projects.

### Use NPM

```
npm install yuanplayer-core --save
```

Then choose a theme for the player, such as `yuanplayer-theme-bluemonday`:

```
npm install yuanplayer-theme-bluemonday --save
```

### Use CDN

```html
<script src='https://cdn.jsdelivr.net/npm/yuanplayer-core@0.0.1-alpha-1/+esm'></script>
<script src='https://cdn.jsdelivr.net/npm/yuanplayer-theme-bluemonday@0.0.1-alpha-1/+esm'></script>
```

## Quick Start

## Options

## API

## Events

## LRC

## Playlist

