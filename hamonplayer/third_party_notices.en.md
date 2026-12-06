---
layout: page
title: Third-Party Notices
lang: en
---

**Applies to: HamonPlayer 1.0.12 (Windows version: Microsoft Store version and setup.exe version; phone version: Android)**

HamonPlayer includes the following third-party software. Each is subject to the terms set by its provider. The notices each license requires are below.

### Windows version

- **NAudio.Core, NAudio.Wasapi** — Version: 2.2.1 / License: MIT / Provider: Mark Heath / https://github.com/naudio/NAudio
- **Vortice.MediaFoundation, Vortice.DirectX** — Version: 3.8.3 / License: MIT / Provider: Amer Koleci and Contributors / https://github.com/amerkoleci/Vortice.Windows
- **Vortice.Mathematics** — Version: 2.1.0 / License: MIT / Provider: Amer Koleci and Contributors / https://github.com/amerkoleci/Vortice.Mathematics
- **SharpGen.Runtime, SharpGen.Runtime.COM** — Version: 2.4.2-beta / License: MIT / Provider: Alexandre Mutel, Jeremy Koritzinsky, Amer Koleci / https://github.com/SharpGenTools/SharpGenTools
- **.NET runtime and libraries** — Version: 10.0 / License: MIT, .NET Library License / Provider: Microsoft Corporation / https://dotnet.microsoft.com/
- **Windows SDK components for .NET (Microsoft.Windows.SDK.NET, WinRT.Runtime)** — Version: 10.0.19041.57 / License: Microsoft Windows SDK license terms / Provider: Microsoft Corporation / https://aka.ms/WinSDKLicenseURL
- **Inno Setup** (only in the installer and uninstaller of the setup.exe version) — Version: 6.6.1 / License: Inno Setup License / Provider: Jordan Russell, Martijn Laan / https://jrsoftware.org/

### Phone version (Android)

- **.NET for Android** (.NET runtime and libraries) — Version: 36.1 (.NET 10) / License: MIT / Provider: .NET Foundation and Contributors / https://github.com/dotnet/android
- **.NET for Android bindings** (components for calling the components below from .NET, such as Xamarin.AndroidX, Xamarin.Google, and Xamarin.Kotlin) — Version: matching the components below / License: MIT / Provider: Microsoft Corporation / https://github.com/dotnet/android-libraries
- **AndroidX Media3** (ExoPlayer, Session, Common, Container, DataSource, Database, Decoder, Extractor) — Version: 1.11.1 / License: Apache License 2.0 / Provider: The Android Open Source Project / https://github.com/androidx/media
- **AndroidX WorkManager** (work-runtime) — Version: 2.12.0 / License: Apache License 2.0 / Provider: The Android Open Source Project / https://developer.android.com/jetpack/androidx/releases/work
- **Other AndroidX libraries** (used by the two above) — Version: Annotation 1.11.0, Annotation Experimental 1.6.0, Arch Core 2.2.0, Collection 1.6.0, Concurrent Futures 1.3.0, Core 1.19.1, Core ViewTree 1.0.0, ExifInterface 1.4.2, Interpolator 1.0.0, Lifecycle 2.11.0, Media 1.8.0, ProfileInstaller 1.4.1, Room 2.8.5, SQLite 2.7.1, Startup 1.2.0, Tracing 2.0.3, VersionedParcelable 1.2.1 / License: Apache License 2.0 / Provider: The Android Open Source Project / https://developer.android.com/jetpack/androidx
- **Guava** (guava, failureaccess, listenablefuture) — Version: guava 33.7.1, failureaccess 1.0.3 / License: Apache License 2.0 / Provider: The Guava Authors / https://github.com/google/guava
- **Error Prone annotations** (error_prone_annotations) — Version: 2.50.0 / License: Apache License 2.0 / Provider: The Error Prone Authors / https://github.com/google/error-prone
- **J2ObjC annotations** (j2objc-annotations) — Version: 3.1 / License: Apache License 2.0 / Provider: Google LLC / https://github.com/google/j2objc
- **JSpecify** — Version: 1.0.1 / License: Apache License 2.0 / Provider: The JSpecify Authors / https://jspecify.dev/
- **JetBrains Java Annotations** — Version: 26.1.0 / License: Apache License 2.0 / Provider: JetBrains s.r.o. / https://github.com/JetBrains/java-annotations
- **Kotlin Standard Library** (kotlin-stdlib) — Version: 2.4.0 / License: Apache License 2.0 / Provider: JetBrains s.r.o. and Kotlin Programming Language contributors / https://kotlinlang.org/
- **kotlinx.coroutines** (core, android) — Version: 1.11.0 / License: Apache License 2.0 / Provider: JetBrains s.r.o. and contributors / https://github.com/Kotlin/kotlinx.coroutines
- **kotlinx-atomicfu** — Version: 0.33.0 / License: Apache License 2.0 / Provider: JetBrains s.r.o. and contributors / https://github.com/Kotlin/kotlinx-atomicfu

HamonPlayer doesn't use any other packages (external libraries).

---

## NAudio.Core, NAudio.Wasapi

Used to check whether other apps are playing sound (so that HamonPlayer can pause when another app plays sound).

```
© Mark Heath 2023

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Vortice.MediaFoundation, Vortice.DirectX, Vortice.Mathematics

Used with Media Foundation (the playback system in Windows) to play songs, show videos, and measure the loudness of songs.

```
Copyright (c) Amer Koleci and Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## SharpGen.Runtime, SharpGen.Runtime.COM

Used by Vortice (above) to call Windows components.

```
(c) 2010-2017 Alexandre Mutel, 2017-2023 Jeremy Koritzinsky, 2023-2024 Amer Koleci

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## .NET runtime and libraries

HamonPlayer is built with .NET 10 and **includes the .NET runtime and libraries it needs to run** (self-contained). You don't need to install .NET separately.

The .NET source code is published under the following MIT License.

```
The MIT License (MIT)

Copyright (c) .NET Foundation and Contributors

All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Redistribution of the included runtime is subject to the .NET Library License (https://dotnet.microsoft.com/dotnet_library_license.htm). Accordingly, §7 of the Terms of Use contains provisions that protect Microsoft and .NET. In summary:

- Microsoft **makes no warranties** for .NET and isn't liable for any damages.
- You won't reverse engineer, decompile, or disassemble .NET, except to the extent that applicable law expressly permits it.
- If you redistribute HamonPlayer, **you must have recipients agree to terms that protect Microsoft and .NET at least as much.**

---

## Windows SDK components for .NET (Microsoft.Windows.SDK.NET, WinRT.Runtime)

Used to call Windows components: to show the current song's name and album art in the Windows media controls and receive the media keys on your keyboard, to read song tags, and, in the Microsoft Store version, to turn starting with Windows on or off.

These components are on Microsoft's redistribution list ("Windows SDK redist lists", https://learn.microsoft.com/en-us/legal/windows-sdk/redist, under "Microsoft.Windows.SDK.NET.Ref"). They are distributed unmodified as part of the app, so that it can call Windows APIs. Redistribution of these components is subject to the Microsoft Windows SDK license terms ("MICROSOFT SOFTWARE LICENSE TERMS — MICROSOFT WINDOWS SOFTWARE DEVELOPMENT KIT (SDK) FOR WINDOWS 10", https://aka.ms/WinSDKLicenseURL). These terms require that recipients agree to terms that protect the components at least as much. Accordingly, §7 of the Terms of Use contains provisions that protect Microsoft and these components.

---

## Inno Setup

Used for the installer and uninstaller of the setup.exe version. It isn't included in the Microsoft Store version.

```
Inno Setup License
==================

Except where otherwise noted, all of the documentation and software included in the Inno
Setup package is copyrighted by Jordan Russell.

Copyright (C) 1997-2025 Jordan Russell. All rights reserved.
Portions Copyright (C) 2000-2025 Martijn Laan. All rights reserved.

This software is provided "as-is," without any express or implied warranty. In no event shall
the author be held liable for any damages arising from the use of this software.

Permission is granted to anyone to use this software for any purpose, including commercial
applications, and to alter and redistribute it, provided that the following conditions are met:

1. All redistributions of source code files must retain all copyright notices that are currently
   in place, and this list of conditions without modification.

2. All redistributions in binary form must retain all occurrences of the above copyright notice
   and web site addresses that are currently in place (for example, in the About boxes).

3. The origin of this software must not be misrepresented; you must not claim that you wrote
   the original software. If you use this software to distribute a product, an acknowledgment
   in the product documentation would be appreciated but is not required.

4. Modified versions in source or binary form must be plainly marked as such, and must not
   be misrepresented as being the original software.


Jordan Russell
jr-2020 AT jrsoftware.org
https://jrsoftware.org/
```

---

## .NET for Android and its bindings (phone version)

The phone version is built with .NET 10, and **the APK includes the .NET for Android runtime and libraries it needs to run**. It also includes the components (bindings) for calling the Android components below from .NET. Both are released under the MIT License.

```
The MIT License (MIT)

Copyright (c) .NET Foundation and Contributors

All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The copyright notice for the bindings is "Copyright (c) .NET Foundation Contributors".

---

## AndroidX, Media3, Guava, Kotlin, and others (phone version)

The phone version uses these to play songs (Media3), to let you control playback from notifications, the lock screen, and headphone buttons (Media3 Session), and to run automatic sync (WorkManager). The other components are used by these. All are released under the Apache License 2.0. Their copyright notices are:

```
AndroidX (Media3, WorkManager and the other AndroidX libraries listed above)
Copyright The Android Open Source Project

Guava (guava, failureaccess, listenablefuture)
Copyright The Guava Authors

Error Prone annotations
Copyright The Error Prone Authors

J2ObjC annotations
Copyright Google LLC

JSpecify
Copyright The JSpecify Authors

JetBrains Java Annotations
Copyright JetBrains s.r.o.

Kotlin Standard Library
Copyright JetBrains s.r.o. and Kotlin Programming Language contributors

kotlinx.coroutines, kotlinx-atomicfu
Copyright JetBrains s.r.o. and contributors
```

kotlinx.coroutines has a NOTICE file. As required by Section 4 (d) of the Apache License 2.0, its contents are:

```
=========================================================================
==  NOTICE file corresponding to the section 4 d of                    ==
==  the Apache License, Version 2.0,                                   ==
==  in this case for the kotlinx.coroutines library.                   ==
=========================================================================

kotlinx.coroutines library.
Copyright 2016-2024 JetBrains s.r.o and contributors
```

The full text of the Apache License 2.0:

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

---

## About these notices

We'll update this document when HamonPlayer starts using more software or updates the versions it uses. If you notice anything missing or wrong, let us know through the support contact (https://github.com/poola-vii/support).

© 2026 poola-vii
