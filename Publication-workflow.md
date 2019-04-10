Make sure you're compliant with the [[setup|Setup]]. You need to use your own project fork.

## Git preparation

1. On your local machine, make sure your local master branch is up to date with the rero master branch:   
    ```
    git fetch rero -p
    git rebase rero master | git pull
    ```
1. Create a new branch to make your edits:
    ```
    git checkout -b [new-branch-name]
    ```

## A new post

If you want to write a new post, use the command `hugo`:

1. `hugo new posts/[name-of-your-post].md`

This command will create a markdown text file in you working directory: `[your-dir]/content/posts/[name-of-your-post].md`. Open this file with your text editor.

`hugo` automatically add some metadata on top of this text file, called the [*Frontmatter*](https://gohugo.io/content-management/front-matter/). Let's consider that the file you've just created is named `my-first-post.md`, the front matter will be as follow:

```toml
---
title: "My First Post"
date: 2019-01-14T06:51:22+01:00
draft: true

---
```

The title is build with the name of the file, the date reflects the time of file creation and by default the publication is tagged as a draft and won't be published unless this line is changed.
