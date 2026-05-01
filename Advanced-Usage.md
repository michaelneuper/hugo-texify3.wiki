## Typography

### Root Font Size

You can adjust the base font size of the site with `rootFontSize` in your `hugo.toml`:

```toml
[params]
rootFontSize = "105%"
```

This scales all text proportionally. The default is `"100%"`.

### CJK Emphasis with Dots

When `emphasisWithDots = true` is set (the default), bold text wrapping CJK characters is rendered with dot-style emphasis instead of bold weight — a common typographic convention in Chinese, Japanese, and Korean typography. This has no effect on non-CJK text.

```toml
[params]
emphasisWithDots = true
```

## Custom CSS

### Custom Styles

Create a `.css` anywhere in the `/static/` directory, ideally you should create a subdirectory called `css/` to store all your css files.

In your `hugo.toml` file, find the `customCSS` property and add the path to your file to the array.

For example, if we created two files called `styles.css` and `vars.css` in `/static/css/`, our `hugo.toml` file would have this:

```toml
customCSS = ["css/styles.css", "css/vars.css"]
```

### Use Another Color Scheme

If you would like to use another color scheme instead of gruvbox, follow these steps:

1. Create a custom css file as outlined above
2. Go to the `hugo-texify3` theme and copy the code inside `/assets/sass/gruvbox.scss`
3. Paste this code inside your custom css file and redefine each color to fit your needs

Additionally, you might want to change the color scheme for code highlighting as well.

To do this, you need to generate a `syntax.css` file with hugo using the following command in the root of your hugo project:

```shell
hugo gen chromastyles --style=STYLE_NAME > static/css/syntax.css
```

Change `STYLE_NAME` to the name of the style you would like to generate (click [here](https://xyproto.github.io/splash/docs/) to see a list of available styles).

Then add `css/syntax.css` to your `customCSS` property.

## Custom Javascript

The steps for using custom javascript are basically the same as the steps for creating custom css.

Create a `.js` anywhere in the `/static/` directory, ideally in a subdirectory called `js/`. Then add the path to your javascript file in the `customJS` property in your `hugo.toml`.

## Add a Favicon

Generate a favicon from an image, emoji or text from [here](https://favicon.io/) then place everything in `/static/images/`.