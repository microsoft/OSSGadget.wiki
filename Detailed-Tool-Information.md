## OSS Characteristics

OSS Characteristics is a very thin wrapper on top of [Application Inspector](https://github.com/Microsoft/ApplicationInspector).
It analyzes a package and gives details on the major characteristics.

## OSS Defog

OSS Defog examines a package's contents for obfuscated text -- specifically, text that is either Base-64- or Hex-encoded. Most
packages do not contain such content, and even the ones that do are usually safe. However, obfuscation has been used to hide malicious
code in open source projects.

## OSS Download

OSS Download provides a shortcut to download a package. This can be useful in a few different scenarios:

* You are operating across multiple package management ecosystems.
* You don't have (or want) native tools installed, like NPM or Python/PIP.
* You need to download many packages, and therefore cannot use a web-browser.

OSS Download takes a Package URL and calls a module specific to the package manager. For example, if an NPM package is requested,
code will run to query the NPM registry for the project, searching for the correct binary. Once found, it downloads it, and
by default, extracts it into a new directory.

Note that for GitHub projects, the `git ls-remote` command is currently needed to enumerate tags, which means that you
need to have git installed and available on the path.

## OSS Find Source

It's often useful to locate the source code to a given package. OSS Find Source works by searching through package metadata
(obtained by querying an API or scraping relevant web pages) for GitHub URLs. It then outputs that list of URLs.

Currently, OSS Find Source is only aware of GitHub. Support for Bitbucket, GitLab, and other sources may be added in
the future.

## OSS Health

As the name suggests, OSS Health estimates the health of an open source package. It does this by collecting various metrics
from a project (currently only supported for GitHub), combining them through an algorithm that we think is reasonable, and displaying
the output.

In this context, we mean "health" to mean, roughly, the likelihood that a package will continue to meet stakeholder
expectations in the future. We can divide this into different areas:

* Will the project continue to address bugs?
* Will there be new/improved features?
* How vibrant is the community?
* What is the so-called "[bus factor](https://en.wikipedia.org/wiki/Bus_factor)"?
* Are security issues addressed promptly?

We recognize that the algorithm implemented isn't perfect, and welcome dialogue and contributions on how to improve it.

## OSS Risk Calculator

OSS Risk Calculator combines two other tools, OSS Health and OSS Characteristics, to calculate a risk score for a project. 
You can ignore the health aspect by passing in the `--no-health` command line option, and the output will be a risk level
in a range from 0 (no risk) to 1 (very high risk).

The algorithm we use could definitely be improved ([#150](https://github.com/microsoft/OSSGadget/issues/150)).
