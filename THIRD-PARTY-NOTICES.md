# Third-party notices for Afterglow

Afterglow is by ThatGirlLeyley. It contains code by other people, under the licences below.

## AuroraOS SDK runtime (GPL-3.0, parts GPL-2.0)

The app is built with the AuroraOS SDK, and the SDK's runtime and the AuroraOS
code it links are part of the app. That code is by the AuroraOS contributors and
is licensed GPL-3.0, with some files (including the network code) under GPL-2.0.

- Source: https://github.com/TeamAuroraOS/AuroraOS
- Licence texts: `LICENSE-GPL-3.0.txt` and `LICENSE-GPL-2.0.txt`, next to this file

## quirc (ISC), the QR code scanner

```
quirc -- QR-code recognition library
Copyright (C) 2010-2012 Daniel Beer <dlbeer@gmail.com>

ISC License
===========

Permission to use, copy, modify, and/or distribute this software for
any purpose with or without fee is hereby granted, provided that the
above copyright notice and this permission notice appear in all
copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL
WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE
AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL
DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR
PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.
```

## Themes

Themes downloaded with Afterglow come from Themezer and ThemePlaza and belong to
their creators. Afterglow only downloads and converts them.

## BearSSL (MIT), used for HTTPS through the SDK

```
Copyright (c) 2016 Thomas Pornin <pornin@bolet.org>

Permission is hereby granted, free of charge, to any person obtaining 
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be 
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, 
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND 
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS
BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN
ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## newlib (BSD-style licences), the C library

The app links newlib, the C library that comes with devkitARM. newlib is made of
many parts, each under its own permissive licence; the full set of notices is in
the file `COPYING.NEWLIB` in newlib's source (https://sourceware.org/newlib/).
