This doc is to be able to give people some idea of Beaker's current status.  It's here to answer questions like "When is the next scheduled Beaker release?", etc.  If you have any questions about Beaker, this should be the first place you go.  If you can't find it here, or in the other [Beaker Docs](https://github.com/puppetlabs/beaker/tree/master/docs), then feel free to contact QE.

# Released Beaker Info

### [Official Status GIF/img](https://static1.squarespace.com/static/514b2ee6e4b0465605f1f1f4/t/581b5773bebafb162af4fb08/1478186874264/)

![](https://static1.squarespace.com/static/514b2ee6e4b0465605f1f1f4/t/581b5773bebafb162af4fb08/1478186874264/)

Official Status Caption Attempt:

Just in time!

### So What's the New Hotness?

- [beaker 3.11.0](https://rubygems.org/gems/beaker/versions/3.11.0) - [Release Notes](https://github.com/puppetlabs/beaker/releases/tag/3.11.0)
- beaker library information can be found [at the docs](https://github.com/puppetlabs/beaker/blob/master/docs/concepts/beaker_libraries.md)

### Any Reason I Should Doubt the Hotness?

This section is for known issues caused by the latest release that are (hopefully) being worked on right now.  It can also include issues that weren't caused by the release, but are known to be affecting people currently.  This is not intended to be a complete list, just a quick at-a-glance view to give people an idea if they should be ducking, or not using the newest stuff out there.

# Development Beaker Info

### But I Need More Hotness!  When is the Next Hotness Coming Out?

------------------->  [**ASAP**](https://tickets.puppetlabs.com/browse/BKR/fixforversion/23901)  <-------------------

Beaker is scheduled to be released every two weeks following the closing of our sprints on Wednesdays.

**Wait, ASAP?** Yes. We're delaying the release to accommodate other internal releases that we could affect.

If you have reason to need a release sooner, create a JIRA issue for this conversation, and we can talk about it there.

### But What Will Be in the Next Hotness?

Our releases are **MINOR** releases, as they typically contain backwards-compatible new functionality
([semver.org](http://semver.org/) for context).

You can check work that has already been merged between the last release and now with this [commit compare page](https://github.com/puppetlabs/beaker/compare/3.11.0...master).

For work that's currently waiting to be merged, check our [github PRs page](https://github.com/puppetlabs/beaker/pulls).