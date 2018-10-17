This doc is to be able to give people some idea of Beaker's current status.  It's here to answer questions like "When is the next scheduled Beaker release?", etc.  If you have any questions about Beaker, this should be the first place you go.  If you can't find it here, or in the other [Beaker Docs](https://github.com/puppetlabs/beaker/tree/master/docs), then feel free to contact QE.

# Released Beaker Info

### [Official Status GIF/img](https://thumbs.gfycat.com/FailingWhichAmericanquarterhorse-size_restricted.gif)

![](https://thumbs.gfycat.com/FailingWhichAmericanquarterhorse-size_restricted.gif)

Official Status Caption Attempt:

Rolling out!

### So What's the New Beaker?

- [beaker 4.0.0](https://rubygems.org/gems/beaker/versions/4.0.0) - [Release Notes](https://github.com/puppetlabs/beaker/releases/tag/4.0.0) - This is a major version, so if you're using pessimistic versioning you'll have to manually update to `~>4.0`. Please see the [upgrade information and guidelines](https://github.com/puppetlabs/beaker/blob/4.0.0/docs/how_to/upgrade_from_3_to_4.md) for more information.
- beaker library information can be found [at the docs](https://github.com/puppetlabs/beaker/blob/master/docs/concepts/beaker_libraries.md)

### Any Reason I Should Doubt Beaker?

This section is for known issues caused by the latest release that are (hopefully) being worked on right now.  It can also include issues that weren't caused by the release, but are known to be affecting people currently.  This is not intended to be a complete list, just a quick at-a-glance view to give people an idea if they should be ducking, or not using the newest stuff out there.

# Development Beaker Info

### But I Need More Beaker!  When is the Next Beaker Coming Out?

------------------->  Soon  <-------------------

Beaker was scheduled to go out Wednesday, October 17th, but we're delaying it for some product releases right now. We're thinking Thursday morning of next week (the 25th), but we'll see what happens & keep you updated here.

Beaker is scheduled to be released every month following the closing of our sprints on Wednesdays.

If you have reason to need a release sooner, create a JIRA issue for this conversation, and we can talk about it there.

### But What Will Be in the Next Beaker?

Our releases are **MINOR** releases, as they typically contain backwards-compatible new functionality
([semver.org](http://semver.org/) for context).

You can check work that has already been merged between the last release and now with this [commit compare page](https://github.com/puppetlabs/beaker/compare/4.0.0...master).

For work that's currently waiting to be merged, check our [github PRs page](https://github.com/puppetlabs/beaker/pulls).