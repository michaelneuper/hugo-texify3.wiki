## Custom CSS

### Using Custom Styles

Create a `.css` anywhere in the `/static/` directory, ideally you should create a subdirectory called `css/` to store all your css files.

In your `config.toml` file, find the `customCSS` property and add the path to your file to the array.

For example, if we created two files called `styles.css` and `vars.css` in `/static/css/`, our `config.toml` file would have this:

```toml
customCSS = ["css/styles.css", "css/vars.css"]
```

### Using Another Color Scheme

If you would like to use another color scheme instead of gruvbox, follow these steps:

1. Create a custom css file as outlined above
2. Go to the `hugo-texify3` theme and copy the code inside `/assets/sass/gruvbox.sass`
3. Paste this code inside your custom css file and redefine each color to fit your needs

## Using Custom Javascript

The steps for using custom javascript are basically the same as the steps for creating custom css.

Create a `.js` anywhere in the `/static/` directory, ideally in a subdirectory called `js/`. Then add the path to your javascript file in the `customJS` property in your `config.toml`.