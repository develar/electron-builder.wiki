electron-builder [configuration](#Config) can be defined 
* in the `package.json` file of your project using the `build` key on the top level:
   ```json
   "build": {
     "appId": "com.example.app"
   }
   ```
* or through the `--config <path/to/yml-or-json5>` option (defaults to `electron-builder.yml` (or `json`, or [json5](http://json5.org))).
   ```yaml
   appId: "com.example.app"
   ```

See [Config](#Config). Or [config json schema](http://electron-userland.github.io/electron-builder/) viewer (experimental).

Most of the options accept `null` — for example, to explicitly set that DMG icon must be default volume icon from the OS and default rules must be not applied (i.e. use application icon as DMG icon), set `dmg.icon` to `null`.

## File Patterns

Hidden files are not ignored by default, but all files that should be ignored, are [ignored by default](#default-file-pattern).

Development dependencies are never copied in any case. You don't need to ignore it explicitly.

[Multiple patterns](#multiple-glob-patterns) are supported. If directory matched, all contents are copied. So, you can just specify `foo` to copy `foo` directory.

Remember that default pattern `**/*` **is not added to your custom** if some of your patterns is not ignore (i.e. not starts with `!`). If you have production dependencies, you need to ensure you add `node_modules/**/*`.
 `package.json` is added to your custom in any case. All default ignores are added in any case — you don't need to repeat it if you configure own patterns.

May be specified in the platform options (e.g. in the [mac](#MacOptions)).

### Multiple Glob Patterns
 ```js
 [
   // match all files
   "**/*",

   // except for js files in the foo/ directory
   "!foo/*.js",

   // unless it's foo/bar.js
   "foo/bar.js",
 ]
 ```
 
### Excluding directories
 
Remember that `!doNotCopyMe/**/*` would match the files *in* the `doNotCopyMe` directory, but not the directory itself, so the [empty directory](https://github.com/gulpjs/gulp/issues/165#issuecomment-32613179) would be created.
Solution — use macro `${/*}`, e.g. `!doNotCopyMe${/*}`.

### File Macros

You can use macros in the file patterns, artifact file name patterns and publish configuration url: 
* `${arch}` — expanded to `ia32`, `x64`. If no `arch`, macro will be removed from your pattern with leading space, `-` and `_` (so, you don't need to worry and can reuse pattern).
* `${os}` — expanded to `mac`, `linux` or `win` according to target platform.
* `${name}` – `package.json` `name`.
* `${productName}` — [Sanitized](https://www.npmjs.com/package/sanitize-filename) product name.
* `${version}`
* `${env.ENV_NAME}` — any environment variable.
* Any property of [AppInfo](https://github.com/electron-userland/electron-builder/wiki/electron-builder#AppInfo) (e.g. `buildVersion`, `buildNumber`).

## Source and Destination Directories
You may also specify custom source and destination directories by using JSON objects instead of simple glob patterns.
Note this only works for `extraFiles` and `extraResources`.
 ```js
 [
   {
     "from": "path/to/source",
     "to": "path/to/destination",
     "filter": ["**/*", "!foo/*.js"]
   }
 ]
 ```
If `from` is given as a relative path, it is relative to the project directory.
If `to` is given as a relative path, it is relative to the app's content directory for `extraFiles` and the app's resource directory for `extraResources`.

`from` and `to` can be files and you can use this to [rename](https://github.com/electron-userland/electron-builder/issues/1119) a file while packaging.

You can use [file macros](#file-macros) in the `from` and `to` fields as well.

### Default File Pattern

[files](#Config-files) defaults to:
* `**/*`
* `!**/node_modules/*/{CHANGELOG.md,README.md,README,readme.md,readme,test,__tests__,tests,powered-test,example,examples,*.d.ts}`
* `!**/node_modules/.bin`
* `!**/*.{o,hprof,orig,pyc,pyo,rbc}`
* `!**/._*`
* `!**/{.DS_Store,.git,.hg,.svn,CVS,RCS,SCCS,__pycache__,thumbs.db,.gitignore,.gitattributes,.editorconfig,.flowconfig,.yarn-metadata.json,.idea,appveyor.yml,.travis.yml,circle.yml,npm-debug.log,.nyc_output,yarn.lock,.yarn-integrity}`

## Artifact File Name Pattern

`${ext}` macro is supported in addition to [file macros](#file-macros).

## Build Version Management
`CFBundleVersion` (macOS) and `FileVersion` (Windows) will be set automatically to `version.build_number` on CI server (Travis, AppVeyor, CircleCI and Bamboo supported).

<!-- do not edit. start of generated block -->
## API

* [electron-builder](#module_electron-builder)
    * [`.AppXOptions`](#AppXOptions)
    * [`.BuildOptions`](#BuildOptions) ⇐ <code>[PublishOptions](electron-publish#PublishOptions)</code>
    * [`.CliOptions`](#CliOptions) ⇐ <code>[PublishOptions](electron-publish#PublishOptions)</code>
    * [`.Config`](#Config) ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>
    * [`.DebOptions`](#DebOptions) ⇐ <code>[LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)</code>
    * [`.DmgContent`](#DmgContent)
    * [`.DmgOptions`](#DmgOptions) ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
    * [`.DmgWindow`](#DmgWindow)
    * [`.LinuxBuildOptions`](#LinuxBuildOptions) ⇐ <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>
    * [`.LinuxTargetSpecificOptions`](#LinuxTargetSpecificOptions) ⇐ <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>
    * [`.MacOptions`](#MacOptions) ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>
    * [`.MasBuildOptions`](#MasBuildOptions) ⇐ <code>[MacOptions](#MacOptions)</code>
    * [`.Metadata`](#Metadata)
    * [`.MetadataDirectories`](#MetadataDirectories)
    * [`.NsisOptions`](#NsisOptions) ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
    * [`.NsisWebOptions`](#NsisWebOptions) ⇐ <code>[NsisOptions](#NsisOptions)</code>
    * [`.PackagerOptions`](#PackagerOptions)
    * [`.PkgOptions`](#PkgOptions) ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
    * [`.PortableOptions`](#PortableOptions) ⇐ <code>[CommonNsisOptions](electron-builder#CommonNsisOptions)</code>
    * [`.SnapOptions`](#SnapOptions) ⇐ <code>[LinuxBuildOptions](#LinuxBuildOptions)</code>
    * [`.SquirrelWindowsOptions`](#SquirrelWindowsOptions) ⇐ <code>[WinBuildOptions](#WinBuildOptions)</code>
    * [`.WinBuildOptions`](#WinBuildOptions) ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>

<a name="AppXOptions"></a>

### `AppXOptions`
AppX Options ([appx](#Config-appx)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**See**: [Windows AppX docs](https://msdn.microsoft.com/en-us/library/windows/apps/br211453.aspx).  
**Properties**

- `backgroundColor` String — The background color of the app tile. See: [Visual Elements](https://msdn.microsoft.com/en-us/library/windows/apps/br211471.aspx).
- `publisher` String — Describes the publisher information in a form `CN=your name exactly as in your cert`. The Publisher attribute must match the publisher subject information of the certificate used to sign a package. By default will be extracted from code sign certificate.
- `displayName` String — A friendly name that can be displayed to users. Corresponds to [Properties.DisplayName](https://msdn.microsoft.com/en-us/library/windows/apps/br211432.aspx).
- `publisherDisplayName` String — A friendly name for the publisher that can be displayed to users. Corresponds to [Properties.PublisherDisplayName](https://msdn.microsoft.com/en-us/library/windows/apps/br211460.aspx).
- `identityName` String — Describes the contents of the package. The Name attribute is case-sensitive. Corresponds to [Identity.Name](https://msdn.microsoft.com/en-us/library/windows/apps/br211441.aspx).

<a name="BuildOptions"></a>

### `BuildOptions` ⇐ <code>[PublishOptions](electron-publish#PublishOptions)</code>
**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[PublishOptions](electron-publish#PublishOptions)</code>  
<a name="CliOptions"></a>

### `CliOptions` ⇐ <code>[PublishOptions](electron-publish#PublishOptions)</code>
**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[PublishOptions](electron-publish#PublishOptions)</code>  
**Properties**

- `mac` Array&lt;String&gt;
- `linux` Array&lt;String&gt;
- `win` Array&lt;String&gt;
- `arch` String
- `x64` Boolean
- `ia32` Boolean
- `armv7l` Boolean
- `dir` Boolean
- `platform` String
- `project` String

<a name="Config"></a>

### `Config` ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>
Configuration Options

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>  
**Properties**

- `appId` = `com.electron.${name}` String — The application id. Used as [CFBundleIdentifier](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-102070) for MacOS and as [Application User Model ID](https://msdn.microsoft.com/en-us/library/windows/desktop/dd378459(v=vs.85).aspx) for Windows (NSIS target only, Squirrel.Windows not supported). It is strongly recommended that an explicit ID be set.
- `copyright` String — The human-readable copyright line for the app. Defaults to `Copyright © year author`.
- `productName` String — As [name](#AppMetadata-name), but allows you to specify a product name for your executable which contains spaces and other special characters not allowed in the [name property](https://docs.npmjs.com/files/package.json#name}).
- `files` Array&lt;String&gt; \| String — A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the [app directory](#MetadataDirectories-app), which specifies which files to include when copying files to create the package. See: [File Patterns](#file-patterns).
- `extraResources` Array&lt;String \| [FilePattern](electron-builder-core#FilePattern)&gt; \| [FilePattern](electron-builder-core#FilePattern) \| String — A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the project directory, when specified, copy the file or directory with matching names directly into the app's resources directory (`Contents/Resources` for MacOS, `resources` for Linux/Windows).<br>Glob rules the same as for [files](#multiple-glob-patterns).
- `extraFiles` Array&lt;String \| [FilePattern](electron-builder-core#FilePattern)&gt; \| [FilePattern](electron-builder-core#FilePattern) \| String — The same as [extraResources](#Config-extraResources) but copy into the app's content directory (`Contents` for MacOS, root directory for Linux/Windows).
- `asar` = `true` [AsarOptions](electron-builder-core#AsarOptions) \| Boolean — Whether to package the application's source code into an archive, using [Electron's archive format](http://electron.atom.io/docs/tutorial/application-packaging/).<br>Node modules, that must be unpacked, will be detected automatically, you don't need to explicitly set [asarUnpack](#Config-asarUnpack) - please file issue if this doesn't work.
- `asarUnpack` Array&lt;String&gt; \| String — A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the [app directory](#MetadataDirectories-app), which specifies which files to unpack when creating the [asar](http://electron.atom.io/docs/tutorial/application-packaging/) archive.
- `fileAssociations` Array&lt;[FileAssociation](electron-builder-core#FileAssociation)&gt; \| [FileAssociation](electron-builder-core#FileAssociation) — File associations.
- `protocols` Array&lt;[Protocol](electron-builder-core#Protocol)&gt; \| [Protocol](electron-builder-core#Protocol) — URL protocol schemes.
- `compression` = `normal` "store" \| "normal" \| "maximum" — The compression level. If you want to rapidly test build, `store` can reduce build time significantly.
- `afterPack` callback — *programmatic API only* The function to be run after pack (but before pack into distributable format and sign). Promise must be returned.
- `beforeBuild` callback — *programmatic API only* The function to be run before dependencies are installed or rebuilt. Works when `npmRebuild` is set to `true`. Promise must be returned. Resolving to `false` will skip dependencies install or rebuild.
- `npmRebuild` = `true` Boolean — Whether to [rebuild](https://docs.npmjs.com/cli/rebuild) native dependencies (`npm rebuild`) before starting to package the app.
- `npmSkipBuildFromSource` = `false` Boolean — Whether to omit using [--build-from-source](https://github.com/mapbox/node-pre-gyp#options) flag when installing app native deps.
- `npmArgs` Array&lt;String&gt; \| String — Additional command line arguments to use when installing app native deps.
- `nodeGypRebuild` = `false` Boolean — Whether to execute `node-gyp rebuild` before starting to package the app.
- `electronDist` String — The path to custom Electron build (e.g. `~/electron/out/R`). Only macOS supported, file issue if need for Linux or Windows.
- `electronDownload` any — The [electron-download](https://github.com/electron-userland/electron-download#usage) options.
- `publish` String \| [GithubOptions](Publishing-Artifacts#GithubOptions) \| [S3Options](Publishing-Artifacts#S3Options) \| [GenericServerOptions](Publishing-Artifacts#GenericServerOptions) \| [BintrayOptions](Publishing-Artifacts#BintrayOptions) \| Array — Array of option objects. Order is important — first item will be used as a default auto-update server. See: [Publish options](https://github.com/electron-userland/electron-builder/wiki/Publishing-Artifacts#publish-options).
- `forceCodeSigning` = `false` Boolean — Whether to fail if application will be not signed (to prevent unsigned app if code signing configuration is not correct).
- `directories` [MetadataDirectories](#MetadataDirectories)
- `electronVersion` String — The version of electron you are packaging for. Defaults to version of `electron`, `electron-prebuilt` or `electron-prebuilt-compile` dependency.
- `muonVersion` String — The version of muon you are packaging for.
- `artifactName` String — The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName}-${version}.${ext}` (some target can have another defaults, see corresponding options).
- `buildVersion` String — The build version. Maps to the `CFBundleVersion` on macOS, and `FileVersion` metadata property on Windows. Defaults to the `version`. If `TRAVIS_BUILD_NUMBER` or `APPVEYOR_BUILD_NUMBER` or `CIRCLE_BUILD_NUM` or `BUILD_NUMBER` or `bamboo.buildNumber` env defined, it will be used as a build version (`version.build_number`).
- `electronCompile` Boolean — Whether to use [electron-compile](http://github.com/electron/electron-compile) to compile app. Defaults to `true` if `electron-compile` in the dependencies. And `false` if in the `devDependencies` or doesn't specified.
- `detectUpdateChannel` = `true` Boolean — Whether to infer update channel from application version prerelease components. e.g. if version `0.12.1-alpha.1`, channel will be set to `alpha`. Otherwise to `latest`.
- `mac` [MacOptions](#MacOptions)
- `mas` [MasBuildOptions](#MasBuildOptions)
- `dmg` [DmgOptions](#DmgOptions)
- `pkg` [PkgOptions](#PkgOptions)
- `win` [WinBuildOptions](#WinBuildOptions)
- `nsis` [NsisOptions](#NsisOptions)
- `nsisWeb` [NsisWebOptions](#NsisWebOptions)
- `portable` [PortableOptions](#PortableOptions)
- `appx` [AppXOptions](#AppXOptions)
- `squirrelWindows` [SquirrelWindowsOptions](#SquirrelWindowsOptions)
- `linux` [LinuxBuildOptions](#LinuxBuildOptions)
- `deb` [DebOptions](#DebOptions)
- `snap` [SnapOptions](#SnapOptions)
- `appimage` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)
- `pacman` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)
- `rpm` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)
- `freebsd` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)
- `p5p` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)
- `apk` [LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)

<a name="DebOptions"></a>

### `DebOptions` ⇐ <code>[LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)</code>
Debian Package Specific Options

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[LinuxTargetSpecificOptions](#LinuxTargetSpecificOptions)</code>  
**Properties**

- `compression` = `xz` "gz" \| "bzip2" \| "xz" — The compression type.
- `priority` String — The [Priority](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Priority) attribute.
- `depends` Array&lt;String&gt; — Package dependencies. Defaults to `["gconf2", "gconf-service", "libnotify4", "libappindicator1", "libxtst6", "libnss3"]`.

<a name="DmgContent"></a>

### `DmgContent`
**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Properties**

- **`x`** Number
- **`y`** Number
- `type` "link" \| "file"
- `name` String — The name of the file within the DMG. Defaults to basename of `path`.
- `path` String

<a name="DmgOptions"></a>

### `DmgOptions` ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
macOS DMG Options ([dmg](#Config-dmg)).

To add license to DMG, create file `license_LANG_CODE.txt` in the build resources. Multiple license files in different languages are supported — use lang postfix (e.g. `_de`, `_ru`)). For example, create files `license_de.txt` and `license_en.txt` in the build resources.
If OS language is german, `license_de.txt` will be displayed. See map of [language code to name](https://github.com/meikidd/iso-639-1/blob/master/src/data.js).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>  
**Properties**

- `background` String — The path to background image (default: `build/background.tiff` or `build/background.png` if exists). The resolution of this file determines the resolution of the installer window. If background is not specified, use `window.size`. Default locations expected background size to be 540x380. See: [DMG with Retina background support](http://stackoverflow.com/a/11204769/1910191).
- `backgroundColor` String — The background color (accepts css colors). Defaults to `#ffffff` (white) if no background image.
- `icon` String — The path to DMG icon (volume icon), which will be shown when mounted, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to the application icon (`build/icon.icns`).
- `iconSize` = `80` Number — The size of all the icons inside the DMG.
- `iconTextSize` = `12` Number — The size of all the icon texts inside the DMG.
- `title` = `${productName} ${version}` String — The title of the produced DMG, which will be shown when mounted (volume name).<br>Macro `${productName}`, `${version}` and `${name}` are supported.
- `contents` Array&lt;[DmgContent](#DmgContent)&gt; — The content — to customize icon locations.
- `format` = `UDZO` "UDRW" \| "UDRO" \| "UDCO" \| "UDZO" \| "UDBZ" \| "ULFO" — The disk image format. `ULFO` (lzfse-compressed image (OS X 10.11+ only)).
- `window` [DmgWindow](#DmgWindow) — The DMG windows position and size. See [dmg.window](#DmgWindow).

<a name="DmgOptions-change-file-icons-location-for-dmg"></a>**Example** *(change file icons location for DMG)*  
```js
{
  "contents": [
    {
      "x": 130,
      "y": 220
    },
    {
      "x": 410,
      "y": 220,
      "type": "link",
      "path": "/Applications"
    }
  ]
}
```
<a name="DmgWindow"></a>

### `DmgWindow`
DMG Windows Position and Size

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Properties**

- `x` = `400` Number — The X position relative to left of the screen.
- `y` = `100` Number — The Y position relative to top of the screen.
- `width` Number — The width. Defaults to background image width or 540.
- `height` Number — The height. Defaults to background image height or 380.

<a name="LinuxBuildOptions"></a>

### `LinuxBuildOptions` ⇐ <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>
Linux Options

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>  
**Properties**

- `category` String — The [application category](https://specifications.freedesktop.org/menu-spec/latest/apa.html#main-category-registry).
- `packageCategory` String — The [package category](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Section). Not applicable for AppImage.
- `description` String — As [description](#AppMetadata-description) from application package.json, but allows you to specify different for Linux.
- `target` = `AppImage` String \| [TargetConfig](electron-builder-core#TargetConfig) \| Array — Target package type: list of `AppImage`, `snap`, `deb`, `rpm`, `freebsd`, `pacman`, `p5p`, `apk`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`.<br>electron-builder [docker image](https://github.com/electron-userland/electron-builder/wiki/Docker) can be used to build Linux targets on any platform. See [Multi platform build](https://github.com/electron-userland/electron-builder/wiki/Multi-Platform-Build). See: [Please do not put an AppImage into another archive like a .zip or .tar.gz](https://github.com/probonopd/AppImageKit/wiki/Creating-AppImages#common-mistake)
- `maintainer` String — The maintainer. Defaults to [author](#AppMetadata-author).
- `vendor` String — The vendor. Defaults to [author](#AppMetadata-author).
- `desktop` Object&lt;String, any&gt; — The [Desktop file](https://developer.gnome.org/integration-guide/stable/desktop-files.html.en) entries (name to value).
- `executableName` String — The executable name. Defaults to `productName`. Cannot be specified per target, allowed only in the `linux`.
- `icon` String — The path to icon set directory, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. The icon filename must contain the size (e.g. 32x32.png) of the icon. By default will be generated automatically based on the macOS icns file.
- `synopsis` String — The [short description](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Description).

<a name="LinuxTargetSpecificOptions"></a>

### `LinuxTargetSpecificOptions` ⇐ <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>
**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[CommonLinuxOptions](electron-builder#CommonLinuxOptions)</code>  
**Properties**

- `depends` Array&lt;String&gt; — Package dependencies.
- `icon` String

<a name="MacOptions"></a>

### `MacOptions` ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>
macOS Options ([mac](#Config-mac)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>  
**Properties**

- `category` String — The application category type, as shown in the Finder via *View -> Arrange by Application Category* when viewing the Applications directory.<br>For example, `"category": "public.app-category.developer-tools"` will set the application category to *Developer Tools*.<br>Valid values are listed in [Apple's documentation](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8).
- `target` Array&lt;[TargetConfig](electron-builder-core#TargetConfig) \| "default" \| "dmg" \| "mas" \| "mas-dev" \| "pkg" \| "7z" \| "zip" \| "tar.xz" \| "tar.lz" \| "tar.gz" \| "tar.bz2" \| "dir"&gt; \| "default" \| "dmg" \| "mas" \| "mas-dev" \| "pkg" \| "7z" \| "zip" \| "tar.xz" \| "tar.lz" \| "tar.gz" \| "tar.bz2" \| "dir" \| [TargetConfig](electron-builder-core#TargetConfig) — The target package type: list of `default`, `dmg`, `mas`, `pkg`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`. Defaults to `default` (dmg and zip for Squirrel.Mac).
- `identity` String — The name of certificate to use when signing. Consider using environment variables [CSC_LINK or CSC_NAME](https://github.com/electron-userland/electron-builder/wiki/Code-Signing) instead of specifying this option. MAS installer identity is specified in the [mas](#MasBuildOptions-identity).
- `icon` = `build/icon.icns` String — The path to application icon.
- `entitlements` String — The path to entitlements file for signing the app. `build/entitlements.mac.plist` will be used if exists (it is a recommended way to set). MAS entitlements is specified in the [mas](#MasBuildOptions-entitlements).
- `entitlementsInherit` String — The path to child entitlements which inherit the security settings for signing frameworks and bundles of a distribution. `build/entitlements.mac.inherit.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.darwin.inherit.plist).<br>This option only applies when signing with `entitlements` provided.
- `bundleVersion` String — The `CFBundleVersion`. Do not use it unless [you need to](https://github.com/electron-userland/electron-builder/issues/565#issuecomment-230678643).
- `helperBundleId` = `${appBundleIdentifier}.helper` String — The bundle identifier to use in the application helper's plist.
- `type` = `distribution` "distribution" \| "development" — Whether to sign app for development or for distribution.
- `extendInfo` any — The extra entries for `Info.plist`.
- `binaries` Array&lt;String&gt; — Paths of any extra binaries that need to be signed.
- `requirements` String — Path of [requirements file](https://developer.apple.com/library/mac/documentation/Security/Conceptual/CodeSigningGuide/RequirementLang/RequirementLang.html) used in signing. Not applicable for MAS.

<a name="MasBuildOptions"></a>

### `MasBuildOptions` ⇐ <code>[MacOptions](#MacOptions)</code>
MAS (Mac Application Store) Options ([mas](#Config-mas)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[MacOptions](#MacOptions)</code>  
**Properties**

- `entitlements` String — The path to entitlements file for signing the app. `build/entitlements.mas.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.mas.plist).
- `entitlementsInherit` String — The path to child entitlements which inherit the security settings for signing frameworks and bundles of a distribution. `build/entitlements.mas.inherit.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.mas.inherit.plist).
- `binaries` Array&lt;String&gt; — Paths of any extra binaries that need to be signed.

<a name="Metadata"></a>

### `Metadata`
Fields in the package.json
Some standard fields should be defined in the `package.json`.

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Properties**

- `repository` String \| [RepositoryInfo](electron-builder-core#RepositoryInfo)
- `dependencies` Object&lt;String, any&gt;
- `version` String
- **`name`** String — The application name.
- `productName` String
- `description` String — The application description.
- `main` String
- `author` [AuthorMetadata](electron-builder-core#AuthorMetadata)
- `homepage` String — The url to the project [homepage](https://docs.npmjs.com/files/package.json#homepage) (NuGet Package `projectUrl` (optional) or Linux Package URL (required)).<br>If not specified and your project repository is public on GitHub, it will be `https://github.com/${user}/${project}` by default.
- `license` String — linux-only.* The [license](https://docs.npmjs.com/files/package.json#license) name.
- `build` [Config](#Config)

<a name="MetadataDirectories"></a>

### `MetadataDirectories`
`directories`

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Properties**

- `buildResources` = `build` String — The path to build resources.
- `output` = `dist` String — The output directory.
- `app` String — The application directory (containing the application package.json), defaults to `app`, `www` or working directory.

<a name="NsisOptions"></a>

### `NsisOptions` ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
NSIS specific options ([nsis](#Config-nsis)).

See [NSIS target notes](https://github.com/electron-userland/electron-builder/wiki/NSIS).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>  
**Properties**

- `oneClick` = `true` Boolean — One-click installation.
- `perMachine` = `false` Boolean — If `oneClick` is `true` (default): Install per all users (per-machine).<br>If `oneClick` is `false`: no install mode installer page (choice per-machine or per-user), always install per-machine.
- `allowElevation` = `true` Boolean — *boring installer only.* Allow requesting for elevation. If false, user will have to restart installer with elevated permissions.
- `allowToChangeInstallationDirectory` = `false` Boolean — *boring installer only.* Whether to allow user to change installation directory.
- `runAfterFinish` = `true` Boolean — *one-click installer only.* Run application after finish.
- `guid` String — See [GUID vs Application Name](https://github.com/electron-userland/electron-builder/wiki/NSIS#guid-vs-application-name).
- `installerIcon` String — The path to installer icon, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerIcon.ico` or application icon.
- `uninstallerIcon` String — The path to uninstaller icon, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/uninstallerIcon.ico` or application icon.
- `installerHeader` = `build/installerHeader.bmp` String — *boring installer only.* `MUI_HEADERIMAGE`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory.
- `installerSidebar` String — *boring installer only.* `MUI_WELCOMEFINISHPAGE_BITMAP`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerSidebar.bmp` or `${NSISDIR}\\Contrib\\Graphics\\Wizard\\nsis3-metro.bmp`
- `uninstallerSidebar` String — *boring installer only.* `MUI_UNWELCOMEFINISHPAGE_BITMAP`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `installerSidebar` option or `build/uninstallerSidebar.bmp` or `build/installerSidebar.bmp` or `${NSISDIR}\\Contrib\\Graphics\\Wizard\\nsis3-metro.bmp`
- `installerHeaderIcon` String — *one-click installer only.* The path to header icon (above the progress bar), relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerHeaderIcon.ico` or application icon.
- `include` String — The path to NSIS include script to customize installer. Defaults to `build/installer.nsh`. See [Custom NSIS script](https://github.com/electron-userland/electron-builder/wiki/NSIS#custom-nsis-script).
- `script` String — The path to NSIS script to customize installer. Defaults to `build/installer.nsi`. See [Custom NSIS script](https://github.com/electron-userland/electron-builder/wiki/NSIS#custom-nsis-script).
- `license` String — The path to EULA license file. Defaults to `license.rtf` or `license.txt` or `eula.rtf` or `eula.txt` (or uppercase variants, e.g. `EULA.txt` or `LICENSE.TXT`).<br>Multiple license files in different languages are supported — use lang postfix (e.g. `_de`, `_ru`)). For example, create files `license_de.txt` and `license_en.txt` in the build resources. If OS language is german, `license_de.txt` will be displayed. See map of [language code to name](https://github.com/meikidd/iso-639-1/blob/master/src/data.js).<br>Appropriate license file will be selected by user OS language.
- `language` String — [LCID Dec](https://msdn.microsoft.com/en-au/goglobal/bb964664.aspx), defaults to `1033`(`English - United States`).
- `multiLanguageInstaller` Boolean — *boring installer only.* Whether to create multi-language installer. Defaults to `unicode` option value. [Not all strings are translated](https://github.com/electron-userland/electron-builder/issues/646#issuecomment-238155800).
- `warningsAsErrors` = `true` Boolean — If `warningsAsErrors` is `true` (default): NSIS will treat warnings as errors. If `warningsAsErrors` is `false`: NSIS will allow warnings.
- `menuCategory` = `false` Boolean \| String — Whether to create submenu for start menu shortcut and program files directory. If `true`, company name will be used. Or string value.
- `artifactName` String — The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName} Setup ${version}.${ext}`.
- `unicode` = `true` Boolean — Whether to create [Unicode installer](http://nsis.sourceforge.net/Docs/Chapter1.html#intro-unicode).
- `deleteAppDataOnUninstall` = `false` Boolean — *one-click installer only.* Whether to delete app data on uninstall.

<a name="NsisWebOptions"></a>

### `NsisWebOptions` ⇐ <code>[NsisOptions](#NsisOptions)</code>
Web Installer Specific Options ([nsisWeb](#Config-nsisWeb)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[NsisOptions](#NsisOptions)</code>  
**Properties**

- `appPackageUrl` String — The application package download URL. Optional — by default computed using publish configuration.<br>URL like `https://example.com/download/latest` allows web installer to be version independent (installer will download latest application package).<br>Custom `X-Arch` http header is set to `32` or `64`.
- `artifactName` String — The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName} Web Setup ${version}.${ext}`.

<a name="PackagerOptions"></a>

### `PackagerOptions`
**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Properties**

- `targets` Map&lt;[Platform](electron-builder-core#Platform) \| Map&lt;[Arch](electron-builder-core#Arch) \| Array&lt;String&gt;&gt;&gt;
- `projectDir` String
- `cscLink` String
- `cscKeyPassword` String
- `cscInstallerLink` String
- `cscInstallerKeyPassword` String
- `platformPackagerFactory` module:electron-builder/out/packagerApi.__type
- `devMetadata` [Metadata](#Metadata) — Deprecated: {tag.description}
- `config` [Config](#Config) \| String
- `appMetadata` [Metadata](#Metadata) — The same as [application package.json](https://github.com/electron-userland/electron-builder/wiki/Options#AppMetadata).<br>Application `package.json` will be still read, but options specified in this object will override.
- `effectiveOptionComputed` callback
- `extraMetadata` any
- `prepackaged` String

<a name="PkgOptions"></a>

### `PkgOptions` ⇐ <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>
macOS Product Archive Options ([pkg](#Config-pkg)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[TargetSpecificOptions](electron-builder-core#TargetSpecificOptions)</code>  
**Properties**

- `scripts` = `build/pkg-scripts` String — The scripts directory, relative to `build` (build resources directory). The scripts can be in any language so long as the files are marked executable and have the appropriate shebang indicating the path to the interpreter. Scripts are required to be executable (`chmod +x file`). See: [Scripting in installer packages](http://macinstallers.blogspot.de/2012/07/scripting-in-installer-packages.html).
- `installLocation` = `/Applications` String — The install location.
- `identity` String

<a name="PortableOptions"></a>

### `PortableOptions` ⇐ <code>[CommonNsisOptions](electron-builder#CommonNsisOptions)</code>
Portable Specific Options ([portable](#Config-portable)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[CommonNsisOptions](electron-builder#CommonNsisOptions)</code>  
**Properties**

- `requestExecutionLevel` = `user` "user" \| "highest" \| "admin" — The [requested execution level](http://nsis.sourceforge.net/Reference/RequestExecutionLevel) for Windows.

<a name="SnapOptions"></a>

### `SnapOptions` ⇐ <code>[LinuxBuildOptions](#LinuxBuildOptions)</code>
[Snap](http://snapcraft.io) Options

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[LinuxBuildOptions](#LinuxBuildOptions)</code>  
**Properties**

- `confinement` = `strict` "devmode" \| "strict" \| "classic" — The type of [confinement](https://snapcraft.io/docs/reference/confinement) supported by the snap.
- `summary` String — The 78 character long summary. Defaults to [productName](#AppMetadata-productName).
- `grade` = `stable` "devel" \| "stable" — The quality grade of the snap. It can be either `devel` (i.e. a development version of the snap, so not to be published to the “stable” or “candidate” channels) or “stable” (i.e. a stable release or release candidate, which can be released to all channels).
- `assumes` Array&lt;String&gt; — The list of features that must be supported by the core in order for this snap to install.
- `buildPackages` Array&lt;String&gt; — The list of debian packages needs to be installed for building this snap.
- `stagePackages` Array&lt;String&gt; — The list of Ubuntu packages to use that are needed to support the `app` part creation. Like `depends` for `deb`. Defaults to `["libnotify4", "libappindicator1", "libxtst6", "libnss3", "libxss1", "fontconfig-config", "gconf2", "libasound2", "pulseaudio"]`.<br>If list contains `default`, it will be replaced to default list, so, `["default", "foo"]` can be used to add custom package `foo` in addition to defaults.
- `plugs` Array&lt;String&gt; — The list of [plugs](https://snapcraft.io/docs/reference/interfaces). Defaults to `["home", "x11", "unity7", "browser-support", "network", "gsettings", "pulseaudio", "opengl"]`.<br>If list contains `default`, it will be replaced to default list, so, `["default", "foo"]` can be used to add custom plug `foo` in addition to defaults.
- `after` Array&lt;String&gt; — Specifies any [parts](https://snapcraft.io/docs/reference/parts) that should be built before this part. Defaults to `["desktop-only""]`.<br>If list contains `default`, it will be replaced to default list, so, `["default", "foo"]` can be used to add custom parts `foo` in addition to defaults.
- `ubuntuAppPlatformContent` String — Specify `ubuntu-app-platform1` to use [ubuntu-app-platform](https://insights.ubuntu.com/2016/11/17/how-to-create-snap-packages-on-qt-applications/). Snap size will be greatly reduced, but it is not recommended for now because "the snaps must be connected before running uitk-gallery for the first time".

<a name="SquirrelWindowsOptions"></a>

### `SquirrelWindowsOptions` ⇐ <code>[WinBuildOptions](#WinBuildOptions)</code>
Squirrel.Windows Options ([squirrelWindows](#Config-squirrelWindows)).

To use Squirrel.Windows please install `electron-builder-squirrel-windows` dependency. Squirrel.Windows target is maintained, but deprecated. Please use `nsis` instead.

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[WinBuildOptions](#WinBuildOptions)</code>  
**Properties**

- `iconUrl` String — A URL to an ICO file to use as the application icon (displayed in Control Panel > Programs and Features). Defaults to the Electron icon.<br>Please note — [local icon file url is not accepted](https://github.com/atom/grunt-electron-installer/issues/73), must be https/http.<br>If you don't plan to build windows installer, you can omit it. If your project repository is public on GitHub, it will be `https://github.com/${u}/${p}/blob/master/build/icon.ico?raw=true` by default.
- `loadingGif` String — The path to a .gif file to display during install. `build/install-spinner.gif` will be used if exists (it is a recommended way to set) (otherwise [default](https://github.com/electron/windows-installer/blob/master/resources/install-spinner.gif)).
- `msi` Boolean — Whether to create an MSI installer. Defaults to `false` (MSI is not created).
- `remoteReleases` String \| Boolean — A URL to your existing updates. Or `true` to automatically set to your GitHub repository. If given, these will be downloaded to create delta updates.
- `remoteToken` String — Authentication token for remote updates
- `useAppIdAsId` Boolean — Use `appId` to identify package instead of `name`.

<a name="WinBuildOptions"></a>

### `WinBuildOptions` ⇐ <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>
Windows Specific Options ([win](#Config-win)).

**Kind**: interface of [<code>electron-builder</code>](#module_electron-builder)  
**Extends**: <code>[PlatformSpecificBuildOptions](electron-builder-core#PlatformSpecificBuildOptions)</code>  
**Properties**

- `target` = `nsis` String \| [TargetConfig](electron-builder-core#TargetConfig) \| Array — Target package type: list of `nsis`, `nsis-web` (Web installer), `portable` (portable app without installation), `appx`, `squirrel`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`. AppX package can be built only on Windows 10.<br>To use Squirrel.Windows please install `electron-builder-squirrel-windows` dependency.
- `signingHashAlgorithms` = `['sha1', 'sha256']` Array&lt;"sha1" \| "sha256"&gt; — Array of signing algorithms used. For AppX `sha256` is always used.
- `icon` = `build/icon.ico` String — The path to application icon.
- `legalTrademarks` String — The trademarks and registered trademarks.
- `certificateFile` String — The path to the *.pfx certificate you want to sign with. Please use it only if you cannot use env variable `CSC_LINK` (`WIN_CSC_LINK`) for some reason. Please see [Code Signing](https://github.com/electron-userland/electron-builder/wiki/Code-Signing).
- `certificatePassword` String — The password to the certificate provided in `certificateFile`. Please use it only if you cannot use env variable `CSC_KEY_PASSWORD` (`WIN_CSC_KEY_PASSWORD`) for some reason. Please see [Code Signing](https://github.com/electron-userland/electron-builder/wiki/Code-Signing).
- `certificateSubjectName` String — The name of the subject of the signing certificate. Required only for EV Code Signing and works only on Windows.
- `certificateSha1` String — The SHA1 hash of the signing certificate. The SHA1 hash is commonly specified when multiple certificates satisfy the criteria specified by the remaining switches. Works only on Windows.
- `additionalCertificateFile` String — The path to an additional certificate file you want to add to the signature block.
- `rfc3161TimeStampServer` = `http://timestamp.comodoca.com/rfc3161` String — The URL of the RFC 3161 time stamp server.
- `timeStampServer` = `http://timestamp.verisign.com/scripts/timstamp.dll` String — The URL of the time stamp server.
- `publisherName` String \| Array&lt;String&gt; — [The publisher name](https://github.com/electron-userland/electron-builder/issues/1187#issuecomment-278972073), exactly as in your code signed certificate. Several names can be provided. Defaults to common name from your code signing certificate.
- `forceCodeSigningVerification` = `true` Boolean — Whether to verify the signature of an available update before installation. The [publisher name](WinBuildOptions#publisherName) will be used for the signature verification.


<!-- end of generated block -->
