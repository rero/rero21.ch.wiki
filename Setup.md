To setup the rero21 configuration:

1. [Install HUGO](https://gohugo.io/getting-started/installing/) and `git`
1. Be sure to have a GitHub account, [with configured keys](https://help.github.com/en/articles/about-ssh).
1. On the GitHub web interface, fork the [rero21](https://github.com/rero/rero21) repository in your account.
1. `git clone git@github.com:[username]/rero21.ch.git` in your working directory.
1. Initialize the theme (git submodule): `git submodule init themes/rero-hugo-bootstrap`
1. Update the theme: `git submodule update themes/rero-hugo-bootstrap`
1. Add the rero repository to your remotes repositories: `git add rero git@github.com:rero/rero21.git`

Now, everything is in place, you're ready to [[edit the rero21 website|Publication workflow]]. 
