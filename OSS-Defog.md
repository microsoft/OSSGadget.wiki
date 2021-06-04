OSS Defog examines a package's contents for obfuscated text -- specifically, text that is either Base-64- or Hex-encoded. Most
packages do not contain such content, and even the ones that do are usually safe. However, obfuscation has been used to hide malicious
code in open source projects.

Usage information from `--help`:

```
Usage: oss-defog [options] package-url...

positional arguments:
  package-url                   package url to analyze (required, multiple allowed), or directory.

The package-url specifier is described at https://github.com/package-url/purl-spec:
  pkg:cargo/rand                The latest version of Rand (via crates.io)
  pkg:cocoapods/AFNetworking    The latest version of AFNetworking (via cocoapods.org)
  pkg:composer/Smarty/Smarty    The latest version of Smarty (via Composer/ Packagist)
  pkg:cpan/Apache-ACEProxy      The latest version of Apache::ACEProxy (via cpan.org)
  pkg:cran/ACNE@0.8.0           Version 0.8.0 of ACNE (via cran.r-project.org)
  pkg:gem/rubytree@*            All versions of RubyTree (via rubygems.org)
  pkg:golang/sigs.k8s.io/yaml   The latest version of sigs.k8s.io/yaml (via proxy.golang.org)
  pkg:github/Microsoft/DevSkim  The latest release of DevSkim (via GitHub)
  pkg:hackage/a50@*             All versions of a50 (via hackage.haskell.org)
  pkg:maven/org.apdplat/deep-qa The latest version of org.apdplat.deep-qa (via repo1.maven.org)
  pkg:npm/express               The latest version of Express (via npm.org)
  pkg:nuget/Newtonsoft.JSON     The latest version of Newtonsoft.JSON (via nuget.org)
  pkg:pypi/django@1.11.1        Version 1.11.1 fo Django (via pypi.org)
  pkg:ubuntu/zerofree           The latest version of zerofree from Ubuntu (via packages.ubuntu.com)
  pkg:vsm/MLNET/07              The latest version of MLNET.07 (from marketplace.visualstudio.com)
  pkg:url/foo@1.0?url=<URL>     The direct URL <URL>


optional arguments:
  --download-directory          the directory to download the package to
  --report-blobs                if set, blobs which cannot be determined to be strings, archives or binaries will be reported on (noisy)
  --minimum-hex-length          if set, overrides the default hex string detection length (default 8 pairs)
  --minimum-base64-length       if set, overrides the default base64 minimum string length (default 1 quad)
  --save-found-binaries-to      if set, encoded binaries which were found will be saved to this directory
  --save-archives-to            if set, encoded compressed files will be saved to this directory
  --save-blobs-to               if set, encoded blobs of indeterminate type will be saved to this directory
  --use-cache                   do not download the package if it is already present in the destination directory
  --help                        show this help message and exit
  --version                     show version number
```