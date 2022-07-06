* [uplug-main](https://metacpan.org/dist/uplug-main) seems to have .jar files included.

* CVEs listed in https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=svn

* jQuery and related JavaScript are embedded in various Perl modules.

* While researching zlib-related issues #36 I came across a couple of modules with embedded libpng, e.g. Tk (Wast #49)

```
$ git ls-files | fgrep '/png.h'
distros/A/Alien-FreeImage/src/Source/LibPNG/png.h
distros/I/Image-PNG-Simple/libpng-1.6.17/png.h
distros/P/Prima-codecs-win32/lib/Prima/codecs/win32/include/png.h
distros/P/Prima-codecs-win64/lib/Prima/codecs/win64/include/png.h
distros/T/Tk/PNG/libpng/png.h
distros/c/cppAdaptive1/src/dlib/external/libpng/png.h
distros/c/cppAdaptive2/src/dlib/external/libpng/png.h
```

* It uses matio 1.5.0 which has at least one vulnerability, see https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=matio (was #47)

# Dpkg

Was #40.

https://metacpan.org/release/GUILLEM/Dpkg-1.21.9/changes

and also https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=dpkg

# libgit2

I've researched some of the version history for Git-Raw's use of libgit2, see

https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=libgit2
https://metacpan.org/dist/Git-Raw/changes
But we need to correlate git commit ids in libgit2 with versions. I've assumed the changes related to the nearest tag but these may not be correct.

Also note that there are additional deps included https://metacpan.org/release/JACQUESG/Git-Raw-0.88/source/deps/libgit2/deps

This includes one issue for zlib
http-parser https://github.com/nodejs/http-parser/
ntlm-client TBD
pcre TBD
winhtt[ TBD
I've created a ticket https://github.com/jacquesg/p5-Git-Raw/issues/223

These deps are part of libgit2. I've sent a separate email to that project regarding zlib.