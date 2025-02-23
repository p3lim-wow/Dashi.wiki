Here are some ways of including Dashi in your addon.

### Warning

Dashi will never be in a stable/consistent state. If you want to use it as-is, please hard-embed it (e.g. using Git subtree/submodule) or cherry-pick what you want. There is no guarantee that anything will stay or even work.

It was designed for my own purposes, and will stay that way, but I'm open to feedback and adding features if they align with my vision/use.

### Automatic

Using an automated packager is the preferred method of embedding the library, as it takes out the overhead of maintaining the latest library version with the addon. By either using [CurseForge's](https://support.curseforge.com/en/support/solutions/articles/9000197281-automatic-packaging) or [BigWigs'](https://github.com/BigWigsMods/packager), you could use some simple metadata markup for retrieving dependencies.

Simply plop the this in to your `.pkgmeta` file and you're off to the races!

```yaml
externals:
  libs/Dashi: # required dependency
    url: https://github.com/p3lim-wow/Dashi
```

See [this article](https://support.curseforge.com/en/support/solutions/articles/9000197281-automatic-packaging) for more information.

### Manual

Either by using [gitmodules](https://www.git-scm.com/docs/gitmodules), [subtrees](https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging) or manually [cloning](https://www.git-scm.com/docs/git-clone) or [downloading the archive](https://blog.github.com/2008-03-03-tarball-downloads/) and extracting, the library can be handled manually if you prefer that.

The former two are _highly_ recommended over the latter.

### TOC

In order for the library to load, it must be loaded from the addon.  
Here's an example TOC file:

```
## Interface: 110000
## Title: MyAddOn

libs\Dashi\embed.xml

...
```