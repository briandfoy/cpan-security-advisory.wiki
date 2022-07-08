This is a document listing items to research.

# Included external binary libraries

## Wx-PdfDocument

This distribution also includes embedded binaries, see https://metacpan.org/release/MDOOTSON/Wx-PdfDocument-0.21/source/MANIFEST
```
mswlibs/builtin/x64/libwxexpat.a
mswlibs/builtin/x64/libwxjpeg.a
mswlibs/builtin/x64/libwxpng.a
mswlibs/builtin/x64/libwxregex.a
mswlibs/builtin/x64/libwxregexu.a
mswlibs/builtin/x64/libwxtiff.a
mswlibs/builtin/x64/libwxzlib.a
mswlibs/builtin/x64/wxexpat.lib
mswlibs/builtin/x64/wxjpeg.lib
mswlibs/builtin/x64/wxpng.lib
mswlibs/builtin/x64/wxregex.lib
mswlibs/builtin/x64/wxregexu.lib
mswlibs/builtin/x64/wxtiff.lib
mswlibs/builtin/x64/wxzlib.lib
mswlibs/builtin/x86/libwxexpat.a
mswlibs/builtin/x86/libwxjpeg.a
mswlibs/builtin/x86/libwxpng.a
mswlibs/builtin/x86/libwxregex.a
mswlibs/builtin/x86/libwxregexu.a
mswlibs/builtin/x86/libwxtiff.a
mswlibs/builtin/x86/libwxzlib.a
mswlibs/builtin/x86/wxexpat.lib
mswlibs/builtin/x86/wxjpeg.lib
mswlibs/builtin/x86/wxpng.lib
mswlibs/builtin/x86/wxregex.lib
mswlibs/builtin/x86/wxregexu.lib
mswlibs/builtin/x86/wxtiff.lib
mswlibs/builtin/x86/wxzlib.lib
```

See #60.

# Included Java .jar and .class files

* [uplug-main](https://metacpan.org/dist/uplug-main) seems to have .jar files included.

# Included JavaScript

There are many modules that include jQuery and other JavaScript
libraries as part of the distribution.

# Included external libraries

## libjpeg

## libpng

* While researching zlib-related issues #36 I came across a couple of modules with embedded libpng, e.g. Tk (Was #49)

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

## matio

PDF-IO-Matlab uses matio 1.5.0 which has at least one vulnerability,
see https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=matio (was #47)

## libgit2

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

# Cryptography

We should look over Changes and any open issues for cryptography-related modules, including
modules in the Digest or Crypt namespaces.

Also see
- File-KeePass
- File-KDBX
- Net-SSH-Perl
- Net-SSLeay
