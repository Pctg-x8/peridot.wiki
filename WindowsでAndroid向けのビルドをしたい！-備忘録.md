[Android NDK](https://developer.android.com/ndk/downloads?hl=ja)

純Windowsではどうにもならんので、WSL環境でビルドします。  
その最、Android SDK/NDKをWindows向けのパッケージで入れた場合Linux向けのバイナリが入ってないので、別途Linux向けパッケージを落としてtoolchainsを上書きする。

クロスコンパイル用のバイナリはr19cではstandalone toolchainを作らなくても良くなった。以下をPATHに通せば(あとは適切なhost tripleを指定すれば)OK

```
$ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/bin
```

ARM64 Androidのhost tripleは`aarch64-linux-android` ただしclangはこれだと見つけられない(末尾にAPI Levelを指定する必要がある)

### expatをビルドする

http://d.hatena.ne.jp/android-memo/20130930

### freetype2をビルドする

https://sourceforge.net/projects/freetype/files/freetype2/2.10.0/

最初はharfbuzzをオフ(`--with-harfbuzz=no`)にしてビルドして、harfbuzzが出来上がったらそれを使ってfreetypeをリビルドする

### libpng16をビルドする

ソースコード: https://sourceforge.net/projects/libpng/files/libpng16/

通常のconfigure->make->make installの順でOK

### ICUをビルドする

下のharfbuzzのconfigureでオフればいいんだけど、一応オンにしておきたいのでこれも別途ビルド

https://github.com/unicode-org/icu/releases から最新のicu4cのソースコードを落としてきて、icu/sourceのなかでconfigure->make->make installする。階層が一個深くなってるので注意  
あと、一回適当なprefixつけてビルド走らせないとconfig/icucross.mkが生成されないみたいでクロスコンパイル指定ができないので注意する

### harfbuzzをビルドする

ソースコード: https://www.freedesktop.org/software/harfbuzz/release/

前提としてglib-2.0が必要 [Git](https://gitlab.gnome.org/GNOME/glib.git/)  
これもconfigure->make->make installでOK
