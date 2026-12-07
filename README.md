# Disqus for Bludit

Disqus is a comment hosting service for web sites. It's necessary to be registered on [Disqus](https://disqus.com) to use this service.

## Install

From the Bludit admin panel: **Plugins → Add a plugin**, then look for it in
the plugins directory.

To install a specific version by hand, download `disqus.zip` from the
[releases](../../releases) and unpack it into `bl-plugins/` so the files end up
in `bl-plugins/disqus/`.

## Releasing

Bump `version` in `metadata.json`, then push a tag with the same version. The
release workflow builds `disqus.zip` and attaches it:

```bash
git tag v4.0.0
git push origin v4.0.0
```

Then open a pull request in [bludit/plugins](https://github.com/bludit/plugins)
updating `version` and `download` in `plugins/disqus.json`.

## Licence

The plugin is MIT. Disqus is a third-party service, an account and a site shortname are needed, see <https://disqus.com>.
