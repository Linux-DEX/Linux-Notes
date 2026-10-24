# Introduction

+ apktool disassembles APKs into resources, AndroidManifest.xml, and smali bytecode - and rebuilds them back.
+ The Swiss knife for static and dynamic Android analysis where you care about permissions, resources, or patching code.
+ Recompiling patched smali into a new APK is its signature move (unlike jadx, which only decompiles).

# Commands

1. **Disassemble an APK (decode):**
```bash
$ apktool d app.apk -o out
```
+ Output: `out/smali/`, `out/res/`, `out/AndroidManifest.xml`.

2. **Rebuild a patched APK:**
```bash
$ apktool b out -o app-patched.apk
```

3. **Sign the rebuilt APK:**
```bash
$ keytool -genkey -v -keystore my.keystore -alias app
$ apksigner sign --ks my.keystore app-patched.apk
```

4. **Install framework files for vendor APKs:**
```bash
$ apktool if framework-res.apk
```

## Options

+ `d`: decode (also `-s` skip sources for resources only, `-r` skip resources).
+ `b`: build (alias `--build`).
+ `-f`: force clean overwrite of the output directory.
+ `-o <dir>`: explicit output name/dir.

## Notes

+ Install on Kali: `apt install apktool`.
+ Install on Arch: `pacman -S apktool`.
+ Repackaged APKs must be re-signed or they will not install; `apksigner` ships with android build-tools.
+ Patch smali manually or use `smali/baksmali` for finer control; jadx can show you what smali to target.
+ On signed-only app stores, remember `adb install app-patched.apk` fails with signature errors until you uninstall the original.
