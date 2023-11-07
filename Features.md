All features are enabled by default in the example site, but you can disable the features you don't want to use in your `hugo.toml`.

## Comments

You can use any comment engine you want, in the example site I use [giscus](https://giscus.app/). Follow the steps of whatever comment engine you would like to use and add the script to `[params.commentEngine]` in your `hugo.toml`.

## Emoji

Emoji are disabled by default. You can enable then globally by setting `enableEmoji = true` in your `hugo.toml` or you can enable them ad hoc per post by setting `enableEmoji: true` in the frontmatter of your post.

## Mathematical Typesetting

Texify3 uses [KaTeX](https://katex.org/) to render math equations, which is much faster than something like [MathJax](https://www.mathjax.org/) (see comparison [here](https://www.intmath.com/cg5/katex-mathjax-comparison.php)). Additionally, the KaTeX scripts are hosted locally, making it even faster.

Math is enabled globally by default, you can disable this behaviour by setting `math = false` in your `hugo.toml`.

Then you can set `math: true` on an ad hoc basis in the frontmatter of every post you would like to enable math for.

## Social Sharing Buttons

Enable/disable the sharing buttons you like to appear on a post in your `hugo.toml`, e.g.

```toml
[params.sharingbuttons]
facebook = false
twitter = true
email = true
linkedin = false
reddit = true
whatsapp = true
hackernews = true
telegram = false
```

## Buy Me a Coffee Widget

Create a Buy Me a Coffee Website Widget from [this page](https://www.buymeacoffee.com/app/button-and-graphics). 

Copy and paste the widget in the `code` variable in your `hugo.toml` like this:

```html
[params.buymeacoffee]
code = """
<script async data-name="BMC-Widget" 
        data-cfasync="true" 
        src="https://cdnjs.buymeacoffee.com/1.0.0/widget.prod.min.js" 
        data-id="michaelneuper" 
        data-description="Like what I do? Buy me a coffee!" 
        data-message="" 
        data-color="#d79921" 
        data-position="Right" 
        data-x_margin="18" 
        data-y_margin="18"
        crossorigin="anonymous">
</script>
"""
```

If you would like to disable the widget, set the `code` variable to an empty string.

## Google Analytics

Follow [these](https://support.google.com/analytics/answer/9539598?hl=en) steps to get your Google tag ID, and set the `googleAnalytics` variable in `hugo.toml` to it.

## PostCSS

Using [PostCSS](https://postcss.org/) with hugo requires some additional configuration. If you want a file to be processed by PostCSS, it has to be placed in the `/assets/` directory.

You can copy and paste the file `/layouts/_default/baseof.html` from the theme to the `/layouts/_default/` directory in your site. 
Then you can add the following code to that file under the section that says `<!-- custom css -->`:

```go
{{ $files := readDir "assets/css/" }}

{{ range $files }}
    {{ if eq (strings.HasSuffix .Name ".css") true }}
        {{ $cssFile := . }}
        {{ $cssContent := readFile (printf "assets/css/%s" $cssFile.Name) | resources.FromString $cssFile.Name }}
        {{ $processedCSS := $cssContent | resources.PostCSS | resources.Minify | resources.Fingerprint }}
        <link rel="stylesheet" href="{{ $processedCSS.Permalink }}" integrity="{{ $processedCSS.Data.Integrity }}">
    {{ end }}
{{ end }}
```

This code will pipe all the css files in the `/assets/css/` directory through PostCSS.

The [autoprefixer](https://github.com/postcss/autoprefixer) and [postcss-import](https://github.com/postcss/postcss-import) plugins are already installed.

To install other plugins, run:

```shell
npm i -D NAME_OF_PLUGIN
```

Then add the plugin to the `postcss.config.json` file.