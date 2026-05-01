All features are enabled by default in the example site, but you can disable the features you don't want to use in your `hugo.toml`.

## Comments

You can use any comment engine you want. Two options are supported:

**Disqus** is built-in — simply set `disqusShortname` in your `hugo.toml`:

```toml
disqusShortname = "your-disqus-shortname"
```

**Any other engine** (Giscus, Remark42, Hyvor, etc.) — follow the setup steps for your chosen engine and paste the embed script into `[params.commentEngine]` in your `hugo.toml`:

```toml
[params.commentEngine]
code = """
<script src="https://giscus.app/client.js"
    data-repo="your-username/your-repo"
    ...
    async>
</script>
"""
```

To disable comments entirely, set `code = ""`.

## Dark Mode

The theme includes a dark mode toggle button in the header. It automatically detects the user's system preference (`prefers-color-scheme`) on first visit and saves their choice in `localStorage` for subsequent visits. No configuration is needed.

## Emoji

Emoji are disabled by default. You can enable them globally by setting `enableEmoji = true` in your `hugo.toml`, or on a per-post basis by setting `enableEmoji: true` in the frontmatter of a post.

## Mathematical Typesetting

TeXify3 uses [KaTeX](https://katex.org/) to render math equations, which is much faster than something like [MathJax](https://www.mathjax.org/) (see comparison [here](https://www.intmath.com/cg5/katex-mathjax-comparison.php)). The KaTeX scripts are hosted locally, making it even faster.

Math is enabled globally by default. You can disable this by setting `math = false` in your `hugo.toml`, then enable it per-post with `math: true` in the frontmatter.

## Mermaid Diagrams

The theme automatically renders fenced code blocks tagged with `mermaid` as diagrams. No configuration is needed.

Example:

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do something]
    B -->|No| D[Do something else]
```
````

See the [Mermaid documentation](https://mermaid.js.org) for supported diagram types.

## Numbered Subtitles

When enabled, headings (h2–h6) in posts are automatically numbered hierarchically (e.g. 1, 1.1, 1.1.1). The table of contents is also numbered to match.

Enable or disable globally in `hugo.toml`:

```toml
[params]
numberedSubtitles = true
```

Or toggle per-post in the frontmatter:

```yaml
---
numberedSubtitles: false
---
```

## Code Block Copy Button

All code blocks automatically get a copy-to-clipboard button. It appears on hover and requires no configuration.

## Social Sharing Buttons

Enable or disable the sharing buttons you want to appear on posts in your `hugo.toml`:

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

Copy and paste the widget script into the `code` variable in your `hugo.toml`:

```toml
[params.buymeacoffee]
code = """
<script async data-name="BMC-Widget" 
        data-cfasync="true" 
        src="https://cdnjs.buymeacoffee.com/1.0.0/widget.prod.min.js" 
        data-id="your-id" 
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

To disable the widget, set `code = ""`.

## DuckDuckGo Search

A DuckDuckGo search box is shown on the blog list page. Enable or disable it in `hugo.toml`:

```toml
[params]
enableDuckDuckGoSearchBox = true
```

## Google Analytics

Follow [these steps](https://support.google.com/analytics/answer/9539598?hl=en) to get your Google tag ID, then set it in `hugo.toml`:

```toml
googleAnalytics = "G-XXXXXXXXXX"
```

## PostCSS

Using [PostCSS](https://postcss.org/) with Hugo requires some additional configuration. If you want a file to be processed by PostCSS, it has to be placed in the `/assets/` directory.

You can copy and paste the file `/layouts/_default/baseof.html` from the theme to the `/layouts/_default/` directory in your site. Then add the following code to that file under the `<!-- custom css -->` comment:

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

This pipes all CSS files in `/assets/css/` through PostCSS.

The [autoprefixer](https://github.com/postcss/autoprefixer) and [postcss-import](https://github.com/postcss/postcss-import) plugins are already installed. To install other plugins:

```shell
npm i -D NAME_OF_PLUGIN
```

Then add the plugin to `postcss.config.json`.
