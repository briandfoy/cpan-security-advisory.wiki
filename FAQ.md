This contains Frequently Asked Questions about CPAN Security Advisories
(CPANSAs).

# How do I report a new security vulnerability?

[CPAN::Audit](https://metacpan.org/dist/CPAN-Audit) is intended for
*published* security issues.

If this is a new or unpublished security vulnerability with Perl or
core Perl modules, then you should report it directly to the Perl
security team as per the
[perl security policy](https://metacpan.org/pod/perlsecpolicy).

If this is a new or unpublished security vulnerability with a CPAN
module, then you should report it directly to the module maintainers.
If the module documents a procedure for reporting security issues,
follow that.  Otherwise use the email addresses for the maintainers.

Please avoid reporting new security issues via the module's issue
tracker, usually https://rt.cpan.org/ or on the module's source
repository.

If this is a new security vulnerability with an external library that
is included with a CPAN module, then you should report it directly to
the library maintainers (following that library's documented security
procedures), as well as the CPAN module authors.

# How do I submit a published security vulnerability?

Use the New Issue button in the
[issue tracker](https://github.com/briandfoy/cpan-security-advisory/issues).

You can also submit a pull request. See the
[CONTRIBUTING](https://github.com/briandfoy/cpan-security-advisory/blob/master/CONTRIBUTING.md)
documentation.

# How can I research published security vulnerabilities?

The
[issue tracker](https://github.com/briandfoy/cpan-security-advisory/issues)
may list distributions that need further research.

A distribution's `Changes` file will usually document any security
fixes.  It may also note any upgrades to included external libraries:
this is useful for documenting any resolved security issues with those
libraries for older versions of that distribution.

Check any external libraries that are included with the distribution.
(This includes compiled libraries such as "zlib" as well as included
JavaScript libraries such as "jQuery".)  Is the version of that
library covered by any security vulnerabilities?

You can search the [NVD](https://nvd.nist.gov/vuln/search) and
[CVE](https://cve.mitre.org/cve/search_cve_list.html) databases, as
well as the library's change log for a list of known vulnerabilities
in older versions of those libraries. (Note that sometimes fixes for
security issues are published that are never reported as CVEs.)

If you know of a vulnerability in an external library, then you
can also search for other distributions that use those libraries.  The
easiest way to do that is to check out a copy of the
[MetaCPAN Extracted Repository](https://github.com/metacpan/metacpan-cpan-extracted)
and search for files there, for example,
```sh
git ls-files | grep -F 'zlib.h'
```
`
