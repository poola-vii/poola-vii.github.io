---
layout: page
title: 第三者ライセンス
---

**対象: HamonPlayer 1.0.12（Windows 版: Microsoft Store 版・setup.exe 版。スマホ版: Android）**

HamonPlayer には、次の第三者ソフトウェアが含まれています。それぞれの提供者が定める条件が適用されます。以下に、ライセンスが求める表示を掲げます。

### Windows 版

- **NAudio.Core、NAudio.Wasapi** — 版: 2.2.1 / ライセンス: MIT / 提供者: Mark Heath / <https://github.com/naudio/NAudio>
- **Vortice.MediaFoundation、Vortice.DirectX** — 版: 3.8.3 / ライセンス: MIT / 提供者: Amer Koleci and Contributors / <https://github.com/amerkoleci/Vortice.Windows>
- **Vortice.Mathematics** — 版: 2.1.0 / ライセンス: MIT / 提供者: Amer Koleci and Contributors / <https://github.com/amerkoleci/Vortice.Mathematics>
- **SharpGen.Runtime、SharpGen.Runtime.COM** — 版: 2.4.2-beta / ライセンス: MIT / 提供者: Alexandre Mutel、Jeremy Koritzinsky、Amer Koleci / <https://github.com/SharpGenTools/SharpGenTools>
- **.NET ランタイムおよびライブラリ** — 版: 10.0 / ライセンス: MIT、.NET Library License / 提供者: Microsoft Corporation / <https://dotnet.microsoft.com/>
- **Windows SDK の .NET 向けの部品（Microsoft.Windows.SDK.NET、WinRT.Runtime）** — 版: 10.0.19041.57 / ライセンス: Microsoft Windows SDK のライセンス条項 / 提供者: Microsoft Corporation / <https://aka.ms/WinSDKLicenseURL>
- **Inno Setup**（setup.exe 版のインストーラとアンインストーラだけ） — 版: 6.6.1 / ライセンス: Inno Setup License / 提供者: Jordan Russell、Martijn Laan / <https://jrsoftware.org/>

### スマホ版（Android）

- **.NET for Android**（.NET のランタイムとライブラリ） — 版: 36.1（.NET 10） / ライセンス: MIT / 提供者: .NET Foundation and Contributors / <https://github.com/dotnet/android>
- **.NET for Android のバインディング**（下の部品を .NET から呼ぶための部品。Xamarin.AndroidX、Xamarin.Google、Xamarin.Kotlin など） — 版: 下の部品の版に合わせたもの / ライセンス: MIT / 提供者: Microsoft Corporation / <https://github.com/dotnet/android-libraries>
- **AndroidX Media3**（ExoPlayer、Session、Common、Container、DataSource、Database、Decoder、Extractor） — 版: 1.11.1 / ライセンス: Apache License 2.0 / 提供者: The Android Open Source Project / <https://github.com/androidx/media>
- **AndroidX WorkManager**（work-runtime） — 版: 2.12.0 / ライセンス: Apache License 2.0 / 提供者: The Android Open Source Project / <https://developer.android.com/jetpack/androidx/releases/work>
- **そのほかの AndroidX のライブラリ**（上の 2 つが使うもの） — 版: Annotation 1.11.0、Annotation Experimental 1.6.0、Arch Core 2.2.0、Collection 1.6.0、Concurrent Futures 1.3.0、Core 1.19.1、Core ViewTree 1.0.0、ExifInterface 1.4.2、Interpolator 1.0.0、Lifecycle 2.11.0、Media 1.8.0、ProfileInstaller 1.4.1、Room 2.8.5、SQLite 2.7.1、Startup 1.2.0、Tracing 2.0.3、VersionedParcelable 1.2.1 / ライセンス: Apache License 2.0 / 提供者: The Android Open Source Project / <https://developer.android.com/jetpack/androidx>
- **Guava**（guava、failureaccess、listenablefuture） — 版: guava 33.7.1、failureaccess 1.0.3 / ライセンス: Apache License 2.0 / 提供者: The Guava Authors / <https://github.com/google/guava>
- **Error Prone の注釈**（error_prone_annotations） — 版: 2.50.0 / ライセンス: Apache License 2.0 / 提供者: The Error Prone Authors / <https://github.com/google/error-prone>
- **J2ObjC の注釈**（j2objc-annotations） — 版: 3.1 / ライセンス: Apache License 2.0 / 提供者: Google LLC / <https://github.com/google/j2objc>
- **JSpecify** — 版: 1.0.1 / ライセンス: Apache License 2.0 / 提供者: The JSpecify Authors / <https://jspecify.dev/>
- **JetBrains Java Annotations** — 版: 26.1.0 / ライセンス: Apache License 2.0 / 提供者: JetBrains s.r.o. / <https://github.com/JetBrains/java-annotations>
- **Kotlin の標準ライブラリ**（kotlin-stdlib） — 版: 2.4.0 / ライセンス: Apache License 2.0 / 提供者: JetBrains s.r.o. and Kotlin Programming Language contributors / <https://kotlinlang.org/>
- **kotlinx.coroutines**（core、android） — 版: 1.11.0 / ライセンス: Apache License 2.0 / 提供者: JetBrains s.r.o. and contributors / <https://github.com/Kotlin/kotlinx.coroutines>
- **kotlinx-atomicfu** — 版: 0.33.0 / ライセンス: Apache License 2.0 / 提供者: JetBrains s.r.o. and contributors / <https://github.com/Kotlin/kotlinx-atomicfu>

HamonPlayer は、これ以外のパッケージ（外部のライブラリ）を使っていません。

---

## NAudio.Core、NAudio.Wasapi

ほかのアプリが音を出しているかを見るために使っています（ほかのアプリが音を出したら一時停止するため）。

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

## Vortice.MediaFoundation、Vortice.DirectX、Vortice.Mathematics

Windows の再生の仕組み（Media Foundation）で、曲を鳴らし、動画を映し、曲の音の大きさを測るために使っています。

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

## SharpGen.Runtime、SharpGen.Runtime.COM

上の Vortice が、Windows の部品を呼ぶために使っています。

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

## .NET ランタイムおよびライブラリ

HamonPlayer は .NET 10 で作られており、**実行に必要な .NET のランタイムとライブラリを同梱しています**（自己完結型）。そのため、利用者が別途 .NET を入れる必要はありません。

.NET のソースコードは、次の MIT ライセンスで公開されています。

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

同梱するランタイムの再頒布には .NET Library License（<https://dotnet.microsoft.com/dotnet_library_license.htm>）が適用されます。これに従い、利用条件 §7 に、Microsoft と .NET を保護する条項を置いています。要点は次のとおりです。

- Microsoft は .NET について**いかなる保証も行わず**、いかなる損害についても責任を負いません。
- 利用者は .NET を、リバースエンジニアリング、逆コンパイル、逆アセンブルしないものとします（適用される法令がこれを明示的に認める範囲を除きます）。
- HamonPlayer を再配布する場合は、**受け取る人にも、Microsoft と .NET を同等以上に保護する条件に同意してもらう**必要があります。

---

## Windows SDK の .NET 向けの部品（Microsoft.Windows.SDK.NET、WinRT.Runtime）

Windows の部品を呼ぶために使っています（今の曲の名前とジャケットの絵を Windows のメディアの欄に出し、キーボードのメディアキーを受ける。曲のタグを読む。Store 版で、Windows の起動時の起動を入れ / 切りする）。

これらは、Microsoft の再頒布の一覧（「Windows SDK redist lists」<https://learn.microsoft.com/en-us/legal/windows-sdk/redist> の「Microsoft.Windows.SDK.NET.Ref」）に載っている部品で、Windows の部品を呼ぶためにアプリの一部として、変えずに配っています。これらの再頒布には、Microsoft Windows SDK のライセンス条項（「MICROSOFT SOFTWARE LICENSE TERMS — MICROSOFT WINDOWS SOFTWARE DEVELOPMENT KIT (SDK) FOR WINDOWS 10」。<https://aka.ms/WinSDKLicenseURL>）が適用されます。この条項は、受け取る人に、これらを同等以上に保護する条件に同意してもらうことを求めています。これに従い、利用条件 §7 に、Microsoft とこれらを保護する条項を置いています。

---

## Inno Setup

setup.exe 版のインストーラとアンインストーラに使っています。Microsoft Store 版には含まれません。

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

## .NET for Android と、そのバインディング（スマホ版）

スマホ版は .NET 10 で作られており、**実行に必要な .NET for Android のランタイムとライブラリを、APK に同梱しています**。下の Android の部品を .NET から呼ぶための部品（バインディング）も同梱しています。どちらも MIT ライセンスで公開されています。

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

バインディングの権利の表示は「Copyright (c) .NET Foundation Contributors」です。

---

## AndroidX、Media3、Guava、Kotlin ほか（スマホ版）

スマホ版で曲を鳴らし（Media3）、通知とロック画面とイヤホンのボタンで操作し（Media3 Session）、自動の持ち出しを動かす（WorkManager）ために使っています。ほかの部品は、これらが使うものです。どれも Apache License 2.0 で公開されています。権利の表示は次のとおりです。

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

kotlinx.coroutines には NOTICE のファイルがあります。Apache License 2.0 の第 4 条 (d) に従い、その内容を次に掲げます。

```
=========================================================================
==  NOTICE file corresponding to the section 4 d of                    ==
==  the Apache License, Version 2.0,                                   ==
==  in this case for the kotlinx.coroutines library.                   ==
=========================================================================

kotlinx.coroutines library.
Copyright 2016-2024 JetBrains s.r.o and contributors
```

Apache License 2.0 の全文です。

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

## この表示について

HamonPlayer が使うソフトウェアを増やしたり、版を上げたりしたときは、この文書を改めます。抜けや誤りに気づかれたときは、問い合わせ窓口（<https://github.com/poola-vii/support>）へお知らせください。

© 2026 poola-vii
