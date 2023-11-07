## Initial Setup

Create your site, change into its directory and initialise it as a git repository by running:

```shell
hugo new site SITE_NAME && cd SITE_NAME && git init
```

Add this theme as a git submodule:

```shell
git submodule add https://github.com/michaelneuper/hugo-texify3.git themes/hugo-texify3
```

Create a basic configuration for your site by running:

```shell
cp themes/hugo-texify3/exampleSite/config.toml .
```

This will copy the `config.toml` file from the example site to your site. 
Feel free to play around with parameters in this file to customise the site to your liking.

## Creating Your Homepage

Create a file called `_index.md` in the root of the `/content/` directory in your site.

This will be the homepage to your site.

## Creating New Posts

To create a new post, run the following command anywhere in your hugo project:

```shell
hugo new posts/POST_NAME.md
```

Replace `POST_NAME` with the name of your post. This will create a new file called `POST_NAME.md` in the `/content/posts/` directory.

Write your post in this file and customise the parameters to your liking.

Posts are written in markdown, you can find a markdown syntax guide [here](https://michaelneuper.github.io/hugo-texify3/posts/markdown-syntax/).