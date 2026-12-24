# Open-source software used by Setay Clips

Setay Clips is built on the open-source projects below. Each one stays under its own
licence. Thank you to everyone who works on them.

| Part | Used for | Licence | Where it comes from |
| --- | --- | --- | --- |
| FFmpeg 9.1 (LGPL build) | Reading, analysing and writing video | LGPL v3 or later | https://ffmpeg.org, built by https://github.com/BtbN/FFmpeg-Builds |
| whisper.cpp (build b5907) | Turning speech into text | MIT | https://github.com/ggml-org/whisper.cpp |
| Whisper `small.en` model | The speech-to-text model itself | MIT | https://github.com/openai/whisper, converted files from https://huggingface.co/ggerganov/whisper.cpp |
| Silero VAD v5.1.2 | Telling speech apart from other sound | MIT | https://github.com/snakers4/silero-vad, converted file from https://huggingface.co/ggml-org/whisper-vad |
| Electron (includes Chromium and Node.js) | The app window | MIT, plus the licences listed in `LICENSES.chromium.html` in the install folder | https://www.electronjs.org |
| React | The screens | MIT | https://react.dev |
| Zustand | Keeping the screens in step | MIT | https://github.com/pmndrs/zustand |

## FFmpeg

This software uses libraries from the FFmpeg project under the LGPL v3.

- FFmpeg is run as a separate helper program. Its files are in the
  `resources\vendor\ffmpeg` folder inside the install folder and are not changed
  in any way.
- The licence texts are in that folder: `LICENSE-LGPL-3.0.txt` and
  `LICENSE-GPL-3.0.txt` (the LGPL is written as an addition to the GPL, so both
  are included).
- The exact build, its settings and where to get its source code are listed in
  `README-FFMPEG.txt` in the same folder. In short: FFmpeg source commit
  `7b14643730` on the `release/9.1` branch of https://github.com/FFmpeg/FFmpeg,
  built with the scripts at https://github.com/BtbN/FFmpeg-Builds (the
  `win64-lgpl-shared` variant, which is made without any GPL-only or non-free
  parts).
- You are free to replace the FFmpeg files in that folder with your own build of
  a compatible version. Setay Clips's own licence does not forbid taking it apart for
  the purpose of making such a replacement work.

The FFmpeg build itself contains further open-source libraries (for example
libass, FreeType, HarfBuzz and FriBidi for drawing captions, and OpenH264, © Cisco
Systems, BSD 2-clause licence, as a fallback video encoder). The full list is the
`--enable-…` entries in `README-FFMPEG.txt`.

## MIT licence

whisper.cpp, the Whisper model, Silero VAD, Electron, React and Zustand are under
the MIT licence:

- whisper.cpp: Copyright (c) 2023-2026 The ggml authors
- Whisper: Copyright (c) 2022 OpenAI
- Silero VAD: Copyright (c) 2020-present Silero Team
- Electron: Copyright (c) Electron contributors; Copyright (c) 2013-2020 GitHub Inc.
- React: Copyright (c) Meta Platforms, Inc. and affiliates
- Zustand: Copyright (c) 2019 Paul Henschel

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

## Fonts

Captions use fonts that are already installed with Windows (Arial Black, Segoe UI,
Impact).

The app's own screens use two bundled fonts, both under the SIL Open Font License 1.1 below:

- Space Grotesk. Copyright 2020 The Space Grotesk Project Authors (https://github.com/floriankarsten/space-grotesk)
- Inter. Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)

```
-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## Test material (not part of the installed app)

`tests/assets/jfk.wav` is an 11-second excerpt of President John F. Kennedy's 1961
inaugural address, a work of the United States government and in the public
domain. It is the sample that ships with whisper.cpp.

`tests/assets/voice-over-game-00.ogg` and `voice-over-game-02.ogg` are two short
test recordings (about 22 seconds each) made for this project by mixing:

- voices from **LibriSpeech** (the "dev-clean-2" mini set), by Vassil Panayotov,
  Guoguo Chen, Daniel Povey and Sanjeev Khudanpur, licence CC BY 4.0,
  https://www.openslr.org/31/ (read from public-domain LibriVox audiobooks); and
- game sound from **"SuperTuxKart 2.x GP with 24% handicap and road tracks"** by
  kimden STK, licence CC BY 3.0, from Wikimedia Commons.

Both were changed: cut, made quieter or louder, and mixed together.
