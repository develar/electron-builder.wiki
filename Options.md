electron-builder [configuration](#module_electron-builder.Config) can be defined 
* in the `package.json` file of your project using the `build` key on the top level
* or through the `--config <path/to/yml-or-json5>` option (defaults to `electron-builder.yml` (or `json`, or [json5](http://json5.org))).

For example, to change icon location for DMG:
```json
"dmg": {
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

As you can see, you need to customize `dmg` options only if you want to provide custom `x, y`.
Don't customize paths to background and icon, — just follow conventions.

Most of the options accept `null` — for example, to explicitly set that DMG icon must be default volume icon from the OS and default rules must be not applied (i.e. use application icon as DMG icon), set `dmg.icon` to `null`.

Most of the options supports inheritance — `f`

## File Patterns

Hidden files are not ignored by default, but all files that should be ignored, are [ignored by default](#default-file-pattern).

Development dependencies are never copied in any case. You don't need to ignore it explicitly.

[Multiple patterns](#multiple-glob-patterns) are supported. If directory matched, all contents are copied. So, you can just specify `foo` to copy `foo` directory.

Remember that default pattern `**/*` **is not added to your custom** if some of your patterns is not ignore (i.e. not starts with `!`).
 `package.json` is added to your custom in any case. All default ignores are added in any case — you don't need to repeat it if you configure own patterns.

May be specified in the platform options (e.g. in the [mac](#module_electron-builder.MacOptions)).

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
    * [`.AfterPackContext`](#module_electron-builder.AfterPackContext)
    * [`.AppXOptions`](#module_electron-builder.AppXOptions)
    * [`.ArtifactCreated`](#module_electron-builder.ArtifactCreated)
    * [`.BuildInfo`](#module_electron-builder.BuildInfo)
    * [`.BuildOptions`](#module_electron-builder.BuildOptions) ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
    * [`.BuildResult`](#module_electron-builder.BuildResult)
    * [`.CliOptions`](#module_electron-builder.CliOptions) ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
    * [`.Config`](#module_electron-builder.Config) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.DebOptions`](#module_electron-builder.DebOptions) ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
    * [`.DmgContent`](#module_electron-builder.DmgContent)
    * [`.DmgOptions`](#module_electron-builder.DmgOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.DmgWindow`](#module_electron-builder.DmgWindow)
    * [`.FileAssociation`](#module_electron-builder.FileAssociation)
    * [`.LinuxBuildOptions`](#module_electron-builder.LinuxBuildOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [`.MacOptions`](#module_electron-builder.MacOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [`.MasBuildOptions`](#module_electron-builder.MasBuildOptions) ⇐ <code>[MacOptions](#module_electron-builder.MacOptions)</code>
    * [`.Metadata`](#module_electron-builder.Metadata)
    * [`.MetadataDirectories`](#module_electron-builder.MetadataDirectories)
    * [`.NsisOptions`](#module_electron-builder.NsisOptions)
    * [`.NsisWebOptions`](#module_electron-builder.NsisWebOptions) ⇐ <code>[NsisOptions](#module_electron-builder.NsisOptions)</code>
    * [`.PackagerOptions`](#module_electron-builder.PackagerOptions)
    * [`.PkgOptions`](#module_electron-builder.PkgOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.PlatformSpecificBuildOptions`](#module_electron-builder.PlatformSpecificBuildOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.Protocol`](#module_electron-builder.Protocol)
    * [`.SnapOptions`](#module_electron-builder.SnapOptions) ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
    * [`.SourceRepositoryInfo`](#module_electron-builder.SourceRepositoryInfo)
    * [`.SquirrelWindowsOptions`](#module_electron-builder.SquirrelWindowsOptions) ⇐ <code>[WinBuildOptions](#module_electron-builder.WinBuildOptions)</code>
    * [`.WinBuildOptions`](#module_electron-builder.WinBuildOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [.Packager](#module_electron-builder.Packager) ⇐ <code>[BuildInfo](#module_electron-builder.BuildInfo)</code>
    * [`.build(rawOptions)`](#module_electron-builder.build) ⇒ <code>Promise</code>
    * [`.createTargets(platforms, type, arch)`](#module_electron-builder.createTargets) ⇒ <code>Map</code>
* [electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)
    * [`.BintrayOptions`](#module_electron-builder-http/out/publishOptions.BintrayOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.GenericServerOptions`](#module_electron-builder-http/out/publishOptions.GenericServerOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.GithubOptions`](#module_electron-builder-http/out/publishOptions.GithubOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.PublishConfiguration`](#module_electron-builder-http/out/publishOptions.PublishConfiguration)
    * [`.S3Options`](#module_electron-builder-http/out/publishOptions.S3Options) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.UpdateInfo`](#module_electron-builder-http/out/publishOptions.UpdateInfo) ⇐ <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code>
    * [`.VersionInfo`](#module_electron-builder-http/out/publishOptions.VersionInfo)
    * [`.githubUrl(options)`](#module_electron-builder-http/out/publishOptions.githubUrl) ⇒ <code>string</code>
    * [`.s3Url(options)`](#module_electron-builder-http/out/publishOptions.s3Url) ⇒ <code>string</code>
* [electron-publish](#module_electron-publish)
    * [`.PublishContext`](#module_electron-publish.PublishContext)
    * [`.PublishOptions`](#module_electron-publish.PublishOptions)
    * [.HttpPublisher](#module_electron-publish.HttpPublisher) ⇐ <code>[Publisher](#module_electron-publish.Publisher)</code>
        * [`.upload(file, safeArtifactName)`](#module_electron-publish.HttpPublisher+upload) ⇒ <code>Promise</code>
        * [`.uploadData(data, fileName)`](#module_electron-publish.HttpPublisher+uploadData) ⇒ <code>Promise</code>
        * [`.doUpload(fileName, dataLength, requestProcessor, file)`](#module_electron-publish.HttpPublisher+doUpload) ⇒ <code>Promise</code>
        * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
        * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
        * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>
    * [.Publisher](#module_electron-publish.Publisher)
        * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
        * [`.upload(file, safeArtifactName)`](#module_electron-publish.Publisher+upload) ⇒ <code>Promise</code>
        * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
        * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>
* [electron-updater/out/api](#module_electron-updater/out/api)
    * [`.FileInfo`](#module_electron-updater/out/api.FileInfo)
    * [`.UpdateCheckResult`](#module_electron-updater/out/api.UpdateCheckResult)
    * [.Provider](#module_electron-updater/out/api.Provider)
        * [`.getLatestVersion()`](#module_electron-updater/out/api.Provider+getLatestVersion) ⇒ <code>Promise</code>
        * [`.setRequestHeaders(value)`](#module_electron-updater/out/api.Provider+setRequestHeaders)
        * [`.getUpdateFile(versionInfo)`](#module_electron-updater/out/api.Provider+getUpdateFile) ⇒ <code>Promise</code>
    * [.UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)
        * [`.progress(handler)`](#module_electron-updater/out/api.UpdaterSignal+progress)
        * [`.updateCancelled(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateCancelled)
        * [`.updateDownloaded(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateDownloaded)
    * [`.getChannelFilename(channel)`](#module_electron-updater/out/api.getChannelFilename) ⇒ <code>string</code>
    * [`.getCurrentPlatform()`](#module_electron-updater/out/api.getCurrentPlatform) ⇒ <code>any</code>
    * [`.getCustomChannelName(channel)`](#module_electron-updater/out/api.getCustomChannelName) ⇒ <code>string</code>
    * [`.getDefaultChannelName()`](#module_electron-updater/out/api.getDefaultChannelName) ⇒ <code>string</code>
* [electron-updater](#module_electron-updater)
    * [`.autoUpdater`](#module_electron-updater.autoUpdater) : <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>
* [electron-updater/out/AppUpdater](#module_electron-updater/out/AppUpdater)
    * [`.Logger`](#module_electron-updater/out/AppUpdater.Logger)
        * [`.error(message)`](#module_electron-updater/out/AppUpdater.Logger+error)
        * [`.info(message)`](#module_electron-updater/out/AppUpdater.Logger+info)
        * [`.warn(message)`](#module_electron-updater/out/AppUpdater.Logger+warn)
    * [.AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater) ⇐ <code>internal:EventEmitter</code>
        * [`.checkForUpdates()`](#module_electron-updater/out/AppUpdater.AppUpdater+checkForUpdates) ⇒ <code>Promise</code>
        * [`.downloadUpdate(cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+downloadUpdate) ⇒ <code>Promise</code>
        * [`.getFeedURL()`](#module_electron-updater/out/AppUpdater.AppUpdater+getFeedURL) ⇒
        * [`.setFeedURL(options)`](#module_electron-updater/out/AppUpdater.AppUpdater+setFeedURL)
        * [`.loadUpdateConfig()`](#module_electron-updater/out/AppUpdater.AppUpdater+loadUpdateConfig) ⇒ <code>Promise</code>
        * [`.quitAndInstall()`](#module_electron-updater/out/AppUpdater.AppUpdater+quitAndInstall)
        * [`.dispatchError(e)`](#module_electron-updater/out/AppUpdater.AppUpdater+dispatchError)
        * [`.doDownloadUpdate(versionInfo, fileInfo, cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+doDownloadUpdate) ⇒ <code>Promise</code>
        * [`.onUpdateAvailable(versionInfo, fileInfo)`](#module_electron-updater/out/AppUpdater.AppUpdater+onUpdateAvailable)

<a name="module_electron-builder"></a>

## electron-builder

* [electron-builder](#module_electron-builder)
    * [`.AfterPackContext`](#module_electron-builder.AfterPackContext)
    * [`.AppXOptions`](#module_electron-builder.AppXOptions)
    * [`.ArtifactCreated`](#module_electron-builder.ArtifactCreated)
    * [`.BuildInfo`](#module_electron-builder.BuildInfo)
    * [`.BuildOptions`](#module_electron-builder.BuildOptions) ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
    * [`.BuildResult`](#module_electron-builder.BuildResult)
    * [`.CliOptions`](#module_electron-builder.CliOptions) ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
    * [`.Config`](#module_electron-builder.Config) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.DebOptions`](#module_electron-builder.DebOptions) ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
    * [`.DmgContent`](#module_electron-builder.DmgContent)
    * [`.DmgOptions`](#module_electron-builder.DmgOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.DmgWindow`](#module_electron-builder.DmgWindow)
    * [`.FileAssociation`](#module_electron-builder.FileAssociation)
    * [`.LinuxBuildOptions`](#module_electron-builder.LinuxBuildOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [`.MacOptions`](#module_electron-builder.MacOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [`.MasBuildOptions`](#module_electron-builder.MasBuildOptions) ⇐ <code>[MacOptions](#module_electron-builder.MacOptions)</code>
    * [`.Metadata`](#module_electron-builder.Metadata)
    * [`.MetadataDirectories`](#module_electron-builder.MetadataDirectories)
    * [`.NsisOptions`](#module_electron-builder.NsisOptions)
    * [`.NsisWebOptions`](#module_electron-builder.NsisWebOptions) ⇐ <code>[NsisOptions](#module_electron-builder.NsisOptions)</code>
    * [`.PackagerOptions`](#module_electron-builder.PackagerOptions)
    * [`.PkgOptions`](#module_electron-builder.PkgOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.PlatformSpecificBuildOptions`](#module_electron-builder.PlatformSpecificBuildOptions) ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
    * [`.Protocol`](#module_electron-builder.Protocol)
    * [`.SnapOptions`](#module_electron-builder.SnapOptions) ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
    * [`.SourceRepositoryInfo`](#module_electron-builder.SourceRepositoryInfo)
    * [`.SquirrelWindowsOptions`](#module_electron-builder.SquirrelWindowsOptions) ⇐ <code>[WinBuildOptions](#module_electron-builder.WinBuildOptions)</code>
    * [`.WinBuildOptions`](#module_electron-builder.WinBuildOptions) ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
    * [.Packager](#module_electron-builder.Packager) ⇐ <code>[BuildInfo](#module_electron-builder.BuildInfo)</code>
    * [`.build(rawOptions)`](#module_electron-builder.build) ⇒ <code>Promise</code>
    * [`.createTargets(platforms, type, arch)`](#module_electron-builder.createTargets) ⇒ <code>Map</code>


-

<a name="module_electron-builder.AfterPackContext"></a>

### `electron-builder.AfterPackContext`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type |
| --- | --- |
| appOutDir | <code>string</code> | 
| packager | <code>[PlatformPackager](Developer-API#module_electron-builder/out/platformPackager.PlatformPackager)</code> | 
| electronPlatformName | <code>string</code> | 
| arch | <code>[Arch](Developer-API#module_electron-builder-core.Arch)</code> | 
| targets | <code>Array</code> | 


-

<a name="module_electron-builder.AppXOptions"></a>

### `electron-builder.AppXOptions`
AppX Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**See**: [Windows AppX docs](https://msdn.microsoft.com/en-us/library/windows/apps/br211453.aspx).  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| backgroundColor | <code>string</code> &#124; <code>null</code> | The background color of the app tile. See: [Visual Elements](https://msdn.microsoft.com/en-us/library/windows/apps/br211471.aspx). |
| publisher | <code>string</code> &#124; <code>null</code> | Describes the publisher information in a form `CN=your name exactly as in your cert`. The Publisher attribute must match the publisher subject information of the certificate used to sign a package. By default will be extracted from code sign certificate. |
| displayName | <code>string</code> &#124; <code>null</code> | A friendly name that can be displayed to users. Corresponds to [Properties.DisplayName](https://msdn.microsoft.com/en-us/library/windows/apps/br211432.aspx). |
| publisherDisplayName | <code>string</code> &#124; <code>null</code> | A friendly name for the publisher that can be displayed to users. Corresponds to [Properties.PublisherDisplayName](https://msdn.microsoft.com/en-us/library/windows/apps/br211460.aspx). |
| identityName | <code>string</code> &#124; <code>null</code> | Describes the contents of the package. The Name attribute is case-sensitive. Corresponds to [Identity.Name](https://msdn.microsoft.com/en-us/library/windows/apps/br211441.aspx). |


-

<a name="module_electron-builder.ArtifactCreated"></a>

### `electron-builder.ArtifactCreated`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type |
| --- | --- |
| packager | <code>[PlatformPackager](Developer-API#module_electron-builder/out/platformPackager.PlatformPackager)</code> | 
| target | <code>[Target](Developer-API#module_electron-builder-core.Target)</code> &#124; <code>null</code> | 
| file | <code>string</code> | 
| data | <code>Buffer</code> | 
| safeArtifactName | <code>string</code> | 
| publishConfig | <code>[PublishConfiguration](Developer-API#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code> | 


-

<a name="module_electron-builder.BuildInfo"></a>

### `electron-builder.BuildInfo`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type |
| --- | --- |
| options | <code>[PackagerOptions](#module_electron-builder.PackagerOptions)</code> | 
| metadata | <code>[Metadata](#module_electron-builder.Metadata)</code> | 
| config | <code>[Config](#module_electron-builder.Config)</code> | 
| projectDir | <code>string</code> | 
| appDir | <code>string</code> | 
| electronVersion | <code>string</code> | 
| isTwoPackageJsonProjectLayoutUsed | <code>boolean</code> | 
| appInfo | <code>[AppInfo](Developer-API#module_electron-builder/out/appInfo.AppInfo)</code> | 
| tempDirManager | <code>[TmpDir](Developer-API#module_electron-builder-util/out/tmp.TmpDir)</code> | 
| repositoryInfo | <code>Promise</code> | 
| isPrepackedAppAsar | <code>boolean</code> | 
| prepackaged | <code>string</code> &#124; <code>null</code> | 
| cancellationToken | <code>[CancellationToken](Developer-API#module_electron-builder-http/out/CancellationToken.CancellationToken)</code> | 


-

<a name="module_electron-builder.BuildOptions"></a>

### `electron-builder.BuildOptions` ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>  

-

<a name="module_electron-builder.BuildResult"></a>

### `electron-builder.BuildResult`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type |
| --- | --- |
| outDir | <code>string</code> | 
| platformToTargets | <code>Map</code> | 


-

<a name="module_electron-builder.CliOptions"></a>

### `electron-builder.CliOptions` ⇐ <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[PublishOptions](Developer-API#module_electron-publish.PublishOptions)</code>  
**Properties**

| Name | Type |
| --- | --- |
| mac | <code>Array</code> | 
| linux | <code>Array</code> | 
| win | <code>Array</code> | 
| arch | <code>string</code> | 
| x64 | <code>boolean</code> | 
| ia32 | <code>boolean</code> | 
| armv7l | <code>boolean</code> | 
| dir | <code>boolean</code> | 
| platform | <code>string</code> | 
| project | <code>string</code> | 


-

<a name="module_electron-builder.Config"></a>

### `electron-builder.Config` ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
Configuration Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| appId | <code>string</code> &#124; <code>null</code> |  | The application id. Used as [CFBundleIdentifier](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-102070) for MacOS and as [Application User Model ID](https://msdn.microsoft.com/en-us/library/windows/desktop/dd378459(v=vs.85).aspx) for Windows (NSIS target only, Squirrel.Windows not supported).<br><br>Defaults to `com.electron.${name}`. It is strongly recommended that an explicit ID be set. |
| copyright | <code>string</code> &#124; <code>null</code> |  | The human-readable copyright line for the app. Defaults to `Copyright © year author`. |
| productName | <code>string</code> &#124; <code>null</code> |  | As [name](#AppMetadata-name), but allows you to specify a product name for your executable which contains spaces and other special characters not allowed in the [name property](https://docs.npmjs.com/files/package.json#name}). |
| files | <code>Array</code> &#124; <code>string</code> &#124; <code>null</code> |  | A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the [app directory](#MetadataDirectories-app), which specifies which files to include when copying files to create the package. See: [File Patterns](#multiple-glob-patterns). |
| extraResources | <code>Array</code> &#124; <code>[FilePattern](Developer-API#module_electron-builder-core.FilePattern)</code> &#124; <code>string</code> &#124; <code>null</code> |  | A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the project directory, when specified, copy the file or directory with matching names directly into the app's resources directory (`Contents/Resources` for MacOS, `resources` for Linux/Windows).<br><br>Glob rules the same as for [files](#multiple-glob-patterns). |
| extraFiles | <code>Array</code> &#124; <code>[FilePattern](Developer-API#module_electron-builder-core.FilePattern)</code> &#124; <code>string</code> &#124; <code>null</code> |  | The same as [extraResources](#Config-extraResources) but copy into the app's content directory (`Contents` for MacOS, root directory for Linux/Windows). |
| asar | <code>[AsarOptions](Developer-API#module_electron-builder-core.AsarOptions)</code> &#124; <code>boolean</code> &#124; <code>null</code> | <code>true</code> | Whether to package the application's source code into an archive, using [Electron's archive format](http://electron.atom.io/docs/tutorial/application-packaging/).<br><br>Node modules, that must be unpacked, will be detected automatically, you don't need to explicitly set [asarUnpack](#Config-asarUnpack) - please file issue if this doesn't work. |
| asarUnpack | <code>Array</code> &#124; <code>string</code> &#124; <code>null</code> |  | A [glob patterns](https://www.npmjs.com/package/glob#glob-primer) relative to the [app directory](#MetadataDirectories-app), which specifies which files to unpack when creating the [asar](http://electron.atom.io/docs/tutorial/application-packaging/) archive. |
| fileAssociations | <code>Array</code> &#124; <code>[FileAssociation](#module_electron-builder.FileAssociation)</code> |  | File associations. |
| protocols | <code>Array</code> &#124; <code>[Protocol](#module_electron-builder.Protocol)</code> |  | URL protocol schemes. |
| compression | <code>&quot;store&quot;</code> &#124; <code>&quot;normal&quot;</code> &#124; <code>&quot;maximum&quot;</code> &#124; <code>null</code> | <code>normal</code> | The compression level. If you want to rapidly test build, `store` can reduce build time significantly. |
| afterPack | <code>callback</code> |  | *programmatic API only* The function to be run after pack (but before pack into distributable format and sign). Promise must be returned. |
| beforeBuild | <code>callback</code> |  | *programmatic API only* The function to be run before dependencies are installed or rebuilt. Works when `npmRebuild` is set to `true`. Promise must be returned. Resolving to `false` will skip dependencies install or rebuild. |
| npmRebuild | <code>boolean</code> | <code>true</code> | Whether to [rebuild](https://docs.npmjs.com/cli/rebuild) native dependencies (`npm rebuild`) before starting to package the app. |
| npmSkipBuildFromSource | <code>boolean</code> | <code>false</code> | Whether to omit using [--build-from-source](https://github.com/mapbox/node-pre-gyp#options) flag when installing app native deps. |
| npmArgs | <code>Array</code> &#124; <code>string</code> &#124; <code>null</code> |  | Additional command line arguments to use when installing app native deps. |
| nodeGypRebuild | <code>boolean</code> | <code>false</code> | Whether to execute `node-gyp rebuild` before starting to package the app. |
| electronDist | <code>string</code> |  | The path to custom Electron build (e.g. `~/electron/out/R`). Only macOS supported, file issue if need for Linux or Windows. |
| electronDownload | <code>any</code> |  | The [electron-download](https://github.com/electron-userland/electron-download#usage) options. |
| publish | <code>null</code> &#124; <code>string</code> &#124; <code>[GithubOptions](Developer-API#module_electron-builder-http/out/publishOptions.GithubOptions)</code> &#124; <code>[S3Options](Developer-API#module_electron-builder-http/out/publishOptions.S3Options)</code> &#124; <code>[GenericServerOptions](Developer-API#module_electron-builder-http/out/publishOptions.GenericServerOptions)</code> &#124; <code>[BintrayOptions](Developer-API#module_electron-builder-http/out/publishOptions.BintrayOptions)</code> &#124; <code>Array</code> |  | Array of option objects. Order is important — first item will be used as a default auto-update server on Windows (NSIS). See: [Publish options](https://github.com/electron-userland/electron-builder/wiki/Publishing-Artifacts#publish-options). |
| forceCodeSigning | <code>boolean</code> | <code>false</code> | Whether to fail if application will be not signed (to prevent unsigned app if code signing configuration is not correct). |
| directories | <code>[MetadataDirectories](#module_electron-builder.MetadataDirectories)</code> &#124; <code>null</code> |  |  |
| electronVersion | <code>string</code> &#124; <code>null</code> |  | The version of electron you are packaging for. Defaults to version of `electron`, `electron-prebuilt` or `electron-prebuilt-compile` dependency. |
| artifactName | <code>string</code> &#124; <code>null</code> |  | The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName}-${version}.${ext}` (some target can have another defaults, see corresponding options).<br><br>Currently supported only for `mas`, `pkg`, `dmg` and `nsis`. |
| buildVersion | <code>string</code> &#124; <code>null</code> |  | The build version. Maps to the `CFBundleVersion` on macOS, and `FileVersion` metadata property on Windows. Defaults to the `version`. If `TRAVIS_BUILD_NUMBER` or `APPVEYOR_BUILD_NUMBER` or `CIRCLE_BUILD_NUM` or `BUILD_NUMBER` or `bamboo.buildNumber` env defined, it will be used as a build version (`version.build_number`). |
| mac | <code>[MacOptions](#module_electron-builder.MacOptions)</code> &#124; <code>null</code> |  |  |
| mas | <code>[MasBuildOptions](#module_electron-builder.MasBuildOptions)</code> &#124; <code>null</code> |  |  |
| dmg | <code>[DmgOptions](#module_electron-builder.DmgOptions)</code> &#124; <code>null</code> |  |  |
| pkg | <code>[PkgOptions](#module_electron-builder.PkgOptions)</code> &#124; <code>null</code> |  |  |
| win | <code>[WinBuildOptions](#module_electron-builder.WinBuildOptions)</code> &#124; <code>null</code> |  |  |
| nsis | <code>[NsisOptions](#module_electron-builder.NsisOptions)</code> &#124; <code>null</code> |  |  |
| nsisWeb | <code>[NsisWebOptions](#module_electron-builder.NsisWebOptions)</code> &#124; <code>null</code> |  |  |
| portable | <code>[NsisOptions](#module_electron-builder.NsisOptions)</code> &#124; <code>null</code> |  |  |
| appx | <code>[AppXOptions](#module_electron-builder.AppXOptions)</code> &#124; <code>null</code> |  |  |
| squirrelWindows | <code>[SquirrelWindowsOptions](#module_electron-builder.SquirrelWindowsOptions)</code> &#124; <code>null</code> |  |  |
| linux | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| deb | <code>[DebOptions](#module_electron-builder.DebOptions)</code> &#124; <code>null</code> |  |  |
| snap | <code>[SnapOptions](#module_electron-builder.SnapOptions)</code> &#124; <code>null</code> |  |  |
| appimage | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| pacman | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| rpm | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| freebsd | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| p5p | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |
| apk | <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code> &#124; <code>null</code> |  |  |


-

<a name="module_electron-builder.DebOptions"></a>

### `electron-builder.DebOptions` ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
Debian Package Specific Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| synopsis | <code>string</code> &#124; <code>null</code> |  | The [short description](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Description). |
| compression | <code>&quot;gz&quot;</code> &#124; <code>&quot;bzip2&quot;</code> &#124; <code>&quot;xz&quot;</code> &#124; <code>null</code> | <code>xz</code> | The compression type. |
| priority | <code>string</code> &#124; <code>null</code> |  | The [Priority](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Priority) attribute. |


-

<a name="module_electron-builder.DmgContent"></a>

### `electron-builder.DmgContent`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| x | <code>number</code> |  |
| y | <code>number</code> |  |
| type | <code>&quot;link&quot;</code> &#124; <code>&quot;file&quot;</code> |  |
| name | <code>string</code> | The name of the file within the DMG. Defaults to basename of `path`. |
| path | <code>string</code> |  |


-

<a name="module_electron-builder.DmgOptions"></a>

### `electron-builder.DmgOptions` ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
`dmg` macOS DMG Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| background | <code>string</code> &#124; <code>null</code> |  | The path to background image (default: `build/background.tiff` or `build/background.png` if exists). The resolution of this file determines the resolution of the installer window. If background is not specified, use `window.size`. Default locations expected background size to be 540x380. See: [DMG with Retina background support](http://stackoverflow.com/a/11204769/1910191). |
| backgroundColor | <code>string</code> &#124; <code>null</code> |  | The background color (accepts css colors). Defaults to `#ffffff` (white) if no background image. |
| icon | <code>string</code> &#124; <code>null</code> |  | The path to DMG icon (volume icon), which will be shown when mounted, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to the application icon (`build/icon.icns`). |
| iconSize | <code>number</code> &#124; <code>null</code> | <code>80</code> | The size of all the icons inside the DMG. |
| iconTextSize | <code>number</code> &#124; <code>null</code> | <code>12</code> | The size of all the icon texts inside the DMG. |
| title | <code>string</code> &#124; <code>null</code> | <code>&quot;${productName} ${version}&quot;</code> | The title of the produced DMG, which will be shown when mounted (volume name).<br><br>Macro `${productName}`, `${version}` and `${name}` are supported. |
| contents | <code>Array</code> |  | The content — to customize icon locations. |
| format | <code>&quot;UDRW&quot;</code> &#124; <code>&quot;UDRO&quot;</code> &#124; <code>&quot;UDCO&quot;</code> &#124; <code>&quot;UDZO&quot;</code> &#124; <code>&quot;UDBZ&quot;</code> &#124; <code>&quot;ULFO&quot;</code> | <code>UDZO</code> | The disk image format. `ULFO` (lzfse-compressed image (OS X 10.11+ only)). |
| window | <code>[DmgWindow](#module_electron-builder.DmgWindow)</code> |  | The DMG windows position and size. See [dmg.window](#DmgWindow). |


-

<a name="module_electron-builder.DmgWindow"></a>

### `electron-builder.DmgWindow`
DMG Windows Position and Size

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>number</code> | <code>400</code> | The X position relative to left of the screen. |
| y | <code>number</code> | <code>100</code> | The Y position relative to top of the screen. |
| width | <code>number</code> |  | The width. Defaults to background image width or 540. |
| height | <code>number</code> |  | The height. Defaults to background image height or 380. |


-

<a name="module_electron-builder.FileAssociation"></a>

### `electron-builder.FileAssociation`
File Associations

macOS (corresponds to [CFBundleDocumentTypes](https://developer.apple.com/library/content/documentation/General/Reference/InfoPlistKeyReference/Articles/CoreFoundationKeys.html#//apple_ref/doc/uid/20001431-101685)) and NSIS only. Array of option objects.

On Windows works only if [nsis.perMachine](https://github.com/electron-userland/electron-builder/wiki/Options#NsisOptions-perMachine) is set to `true`.

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| ext | <code>string</code> &#124; <code>Array</code> |  | The extension (minus the leading period). e.g. `png`. |
| name | <code>string</code> &#124; <code>null</code> |  | The name. e.g. `PNG`. Defaults to `ext`. |
| description | <code>string</code> &#124; <code>null</code> |  | *windows-only.* The description. |
| icon | <code>string</code> &#124; <code>null</code> |  | The path to icon (`.icns` for MacOS and `.ico` for Windows), relative to `build` (build resources directory). Defaults to `${firstExt}.icns`/`${firstExt}.ico` (if several extensions specified, first is used) or to application icon. |
| role | <code>string</code> | <code>&quot;Editor&quot;</code> | *macOS-only* The app’s role with respect to the type. The value can be `Editor`, `Viewer`, `Shell`, or `None`. Corresponds to `CFBundleTypeRole`. |
| isPackage | <code>boolean</code> |  | *macOS-only* Whether the document is distributed as a bundle. If set to true, the bundle directory is treated as a file. Corresponds to `LSTypeIsPackage`. |


-

<a name="module_electron-builder.LinuxBuildOptions"></a>

### `electron-builder.LinuxBuildOptions` ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
Linux Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| category | <code>string</code> &#124; <code>null</code> | The [application category](https://specifications.freedesktop.org/menu-spec/latest/apa.html#main-category-registry). |
| packageCategory | <code>string</code> &#124; <code>null</code> | The [package category](https://www.debian.org/doc/debian-policy/ch-controlfields.html#s-f-Section). Not applicable for AppImage. |
| description | <code>string</code> &#124; <code>null</code> | As [description](#AppMetadata-description) from application package.json, but allows you to specify different for Linux. |
| target | <code>null</code> &#124; <code>string</code> &#124; <code>[TargetConfig](Developer-API#module_electron-builder-core.TargetConfig)</code> &#124; <code>Array</code> | Target package type: list of `AppImage`, `snap`, `deb`, `rpm`, `freebsd`, `pacman`, `p5p`, `apk`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`. Defaults to `AppImage`.<br><br>electron-builder [docker image](https://github.com/electron-userland/electron-builder/wiki/Docker) can be used to build Linux targets on any platform. See [Multi platform build](https://github.com/electron-userland/electron-builder/wiki/Multi-Platform-Build). |
| maintainer | <code>string</code> &#124; <code>null</code> | The maintainer. Defaults to [author](#AppMetadata-author). |
| vendor | <code>string</code> &#124; <code>null</code> | The vendor. Defaults to [author](#AppMetadata-author). |
| desktop | <code>[__type](Developer-API#module_electron-builder/out/packagerApi.__type)</code> &#124; <code>null</code> | The [Desktop file](https://developer.gnome.org/integration-guide/stable/desktop-files.html.en) entries (name to value). |
| afterInstall | <code>string</code> &#124; <code>null</code> |  |
| afterRemove | <code>string</code> &#124; <code>null</code> |  |
| depends | <code>Array</code> &#124; <code>null</code> | Package dependencies. Defaults to `["gconf2", "gconf-service", "libnotify4", "libappindicator1", "libxtst6", "libnss3"]` for `deb`. |
| executableName | <code>string</code> &#124; <code>null</code> | The executable name. Defaults to `productName`. Cannot be specified per target, allowed only in the `linux`. |
| icon | <code>string</code> | The path to icon set directory, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. The icon filename must contain the size (e.g. 32x32.png) of the icon. By default will be generated automatically based on the macOS icns file. |


-

<a name="module_electron-builder.MacOptions"></a>

### `electron-builder.MacOptions` ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
macOS Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| category | <code>string</code> &#124; <code>null</code> |  | The application category type, as shown in the Finder via *View -> Arrange by Application Category* when viewing the Applications directory.<br><br>For example, `"category": "public.app-category.developer-tools"` will set the application category to *Developer Tools*.<br><br>Valid values are listed in [Apple's documentation](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8). |
| target | <code>Array</code> &#124; <code>&quot;default&quot;</code> &#124; <code>&quot;dmg&quot;</code> &#124; <code>&quot;mas&quot;</code> &#124; <code>&quot;pkg&quot;</code> &#124; <code>&quot;7z&quot;</code> &#124; <code>&quot;zip&quot;</code> &#124; <code>&quot;tar.xz&quot;</code> &#124; <code>&quot;tar.lz&quot;</code> &#124; <code>&quot;tar.gz&quot;</code> &#124; <code>&quot;tar.bz2&quot;</code> &#124; <code>&quot;dir&quot;</code> &#124; <code>[TargetConfig](Developer-API#module_electron-builder-core.TargetConfig)</code> &#124; <code>null</code> |  | The target package type: list of `default`, `dmg`, `mas`, `pkg`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`. Defaults to `default` (dmg and zip for Squirrel.Mac). |
| identity | <code>string</code> &#124; <code>null</code> |  | The name of certificate to use when signing. Consider using environment variables [CSC_LINK or CSC_NAME](https://github.com/electron-userland/electron-builder/wiki/Code-Signing) instead of specifying this option. MAS installer identity is specified in the [mas](#MasBuildOptions-identity). |
| icon | <code>string</code> &#124; <code>null</code> | <code>&quot;build/icon.icns&quot;</code> | The path to application icon. |
| entitlements | <code>string</code> &#124; <code>null</code> |  | The path to entitlements file for signing the app. `build/entitlements.mac.plist` will be used if exists (it is a recommended way to set). MAS entitlements is specified in the [mas](#MasBuildOptions-entitlements). |
| entitlementsInherit | <code>string</code> &#124; <code>null</code> |  | The path to child entitlements which inherit the security settings for signing frameworks and bundles of a distribution. `build/entitlements.mac.inherit.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.darwin.inherit.plist).<br><br>This option only applies when signing with `entitlements` provided. |
| bundleVersion | <code>string</code> &#124; <code>null</code> |  | The `CFBundleVersion`. Do not use it unless [you need to](see (https://github.com/electron-userland/electron-builder/issues/565#issuecomment-230678643)). |
| helperBundleId | <code>string</code> &#124; <code>null</code> | <code>&quot;${appBundleIdentifier}.helper&quot;</code> | The bundle identifier to use in the application helper's plist. |
| type | <code>&quot;distribution&quot;</code> &#124; <code>&quot;development&quot;</code> &#124; <code>null</code> | <code>distribution</code> | Whether to sign app for development or for distribution. |
| extendInfo | <code>any</code> |  | The extra entries for `Info.plist`. |


-

<a name="module_electron-builder.MasBuildOptions"></a>

### `electron-builder.MasBuildOptions` ⇐ <code>[MacOptions](#module_electron-builder.MacOptions)</code>
MAS (Mac Application Store) Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[MacOptions](#module_electron-builder.MacOptions)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| entitlements | <code>string</code> &#124; <code>null</code> | The path to entitlements file for signing the app. `build/entitlements.mas.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.mas.plist). |
| entitlementsInherit | <code>string</code> &#124; <code>null</code> | The path to child entitlements which inherit the security settings for signing frameworks and bundles of a distribution. `build/entitlements.mas.inherit.plist` will be used if exists (it is a recommended way to set). Otherwise [default](https://github.com/electron-userland/electron-osx-sign/blob/master/default.entitlements.mas.inherit.plist). |


-

<a name="module_electron-builder.Metadata"></a>

### `electron-builder.Metadata`
Fields in the package.json
Some standard fields should be defined in the `package.json`.

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| repository | <code>string</code> &#124; <code>[RepositoryInfo](Developer-API#module_electron-builder-core.RepositoryInfo)</code> &#124; <code>null</code> |  |
| dependencies | <code>[__type](Developer-API#module_electron-builder/out/packagerApi.__type)</code> |  |
| version | <code>string</code> |  |
| name | <code>string</code> | The application name. |
| productName | <code>string</code> &#124; <code>null</code> |  |
| description | <code>string</code> | The application description. |
| main | <code>string</code> &#124; <code>null</code> |  |
| author | <code>[AuthorMetadata](Developer-API#module_electron-builder-core.AuthorMetadata)</code> |  |
| homepage | <code>string</code> &#124; <code>null</code> | The url to the project [homepage](https://docs.npmjs.com/files/package.json#homepage) (NuGet Package `projectUrl` (optional) or Linux Package URL (required)).<br><br>If not specified and your project repository is public on GitHub, it will be `https://github.com/${user}/${project}` by default. |
| license | <code>string</code> &#124; <code>null</code> | linux-only.* The [license](https://docs.npmjs.com/files/package.json#license) name. |
| build | <code>[Config](#module_electron-builder.Config)</code> |  |


-

<a name="module_electron-builder.MetadataDirectories"></a>

### `electron-builder.MetadataDirectories`
`directories`

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| buildResources | <code>string</code> &#124; <code>null</code> | <code>&quot;build&quot;</code> | The path to build resources. |
| output | <code>string</code> &#124; <code>null</code> | <code>&quot;dist&quot;</code> | The output directory. |
| app | <code>string</code> &#124; <code>null</code> |  | The application directory (containing the application package.json), defaults to `app`, `www` or working directory. |


-

<a name="module_electron-builder.NsisOptions"></a>

### `electron-builder.NsisOptions`
NSIS specific options
See [NSIS target notes](https://github.com/electron-userland/electron-builder/wiki/NSIS).

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| oneClick | <code>boolean</code> | <code>true</code> | One-click installation. |
| perMachine | <code>boolean</code> | <code>false</code> | If `oneClick` is `true` (default): Install per all users (per-machine).<br><br>If `oneClick` is `false`: no install mode installer page (choice per-machine or per-user), always install per-machine. |
| allowElevation | <code>boolean</code> | <code>true</code> | *boring installer only.* Allow requesting for elevation. If false, user will have to restart installer with elevated permissions. |
| allowToChangeInstallationDirectory | <code>boolean</code> | <code>false</code> | *boring installer only.* Whether to allow user to change installation directory. |
| runAfterFinish | <code>boolean</code> | <code>true</code> | *one-click installer only.* Run application after finish. |
| guid | <code>string</code> &#124; <code>null</code> |  | See [GUID vs Application Name](https://github.com/electron-userland/electron-builder/wiki/NSIS#guid-vs-application-name). |
| installerIcon | <code>string</code> &#124; <code>null</code> |  | The path to installer icon, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerIcon.ico` or application icon. |
| installerHeader | <code>string</code> &#124; <code>null</code> | <code>&quot;build/installerHeader.bmp&quot;</code> | *boring installer only.* `MUI_HEADERIMAGE`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. |
| installerSidebar | <code>string</code> &#124; <code>null</code> |  | *boring installer only.* `MUI_WELCOMEFINISHPAGE_BITMAP`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerSidebar.bmp` or `${NSISDIR}\\Contrib\\Graphics\\Wizard\\nsis3-metro.bmp` |
| uninstallerSidebar | <code>string</code> &#124; <code>null</code> |  | *boring installer only.* `MUI_UNWELCOMEFINISHPAGE_BITMAP`, relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `installerSidebar` option or `build/uninstallerSidebar.bmp` or `build/installerSidebar.bmp` or `${NSISDIR}\\Contrib\\Graphics\\Wizard\\nsis3-metro.bmp` |
| installerHeaderIcon | <code>string</code> &#124; <code>null</code> |  | *one-click installer only.* The path to header icon (above the progress bar), relative to the the [build resources](https://github.com/electron-userland/electron-builder/wiki/Options#MetadataDirectories-buildResources) or to the project directory. Defaults to `build/installerHeaderIcon.ico` or application icon. |
| include | <code>string</code> &#124; <code>null</code> |  | The path to NSIS include script to customize installer. Defaults to `build/installer.nsh`. See [Custom NSIS script](https://github.com/electron-userland/electron-builder/wiki/NSIS#custom-nsis-script). |
| script | <code>string</code> &#124; <code>null</code> |  | The path to NSIS script to customize installer. Defaults to `build/installer.nsi`. See [Custom NSIS script](https://github.com/electron-userland/electron-builder/wiki/NSIS#custom-nsis-script). |
| license | <code>string</code> &#124; <code>null</code> |  | The path to EULA license file. Defaults to `build/license.rtf` or `build/license.txt`. |
| language | <code>string</code> &#124; <code>null</code> |  | [LCID Dec](https://msdn.microsoft.com/en-au/goglobal/bb964664.aspx), defaults to `1033`(`English - United States`). |
| multiLanguageInstaller | <code>boolean</code> |  | *boring installer only.* Whether to create multi-language installer. Defaults to `unicode` option value. [Not all strings are translated](https://github.com/electron-userland/electron-builder/issues/646#issuecomment-238155800). |
| warningsAsErrors | <code>boolean</code> | <code>true</code> | If `warningsAsErrors` is `true` (default): NSIS will treat warnings as errors. If `warningsAsErrors` is `false`: NSIS will allow warnings. |
| menuCategory | <code>boolean</code> &#124; <code>string</code> | <code>false</code> | Whether to create submenu for start menu shortcut and program files directory. If `true`, company name will be used. Or string value. |
| artifactName | <code>string</code> &#124; <code>null</code> |  | The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName} Setup ${version}.${ext}`. |
| unicode | <code>boolean</code> | <code>true</code> | Whether to create [Unicode installer](http://nsis.sourceforge.net/Docs/Chapter1.html#intro-unicode). |
| deleteAppDataOnUninstall | <code>boolean</code> | <code>false</code> | *one-click installer only.* Whether to delete app data on uninstall. |


-

<a name="module_electron-builder.NsisWebOptions"></a>

### `electron-builder.NsisWebOptions` ⇐ <code>[NsisOptions](#module_electron-builder.NsisOptions)</code>
Web Installer Specific Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[NsisOptions](#module_electron-builder.NsisOptions)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| appPackageUrl | <code>string</code> &#124; <code>null</code> | The application package download URL. Optional — by default computed using publish configuration.<br><br>URL like `https://example.com/download/latest` allows web installer to be version independent (installer will download latest application package).<br><br>Custom `X-Arch` http header is set to `32` or `64`. |
| artifactName | <code>string</code> &#124; <code>null</code> | The [artifact file name pattern](https://github.com/electron-userland/electron-builder/wiki/Options#artifact-file-name-pattern). Defaults to `${productName} Web Setup ${version}.${ext}`. |


-

<a name="module_electron-builder.PackagerOptions"></a>

### `electron-builder.PackagerOptions`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| targets | <code>Map</code> |  |
| projectDir | <code>string</code> &#124; <code>null</code> |  |
| cscLink | <code>string</code> &#124; <code>null</code> |  |
| cscKeyPassword | <code>string</code> &#124; <code>null</code> |  |
| cscInstallerLink | <code>string</code> &#124; <code>null</code> |  |
| cscInstallerKeyPassword | <code>string</code> &#124; <code>null</code> |  |
| platformPackagerFactory | <code>[__type](Developer-API#module_electron-builder/out/packagerApi.__type)</code> &#124; <code>null</code> |  |
| devMetadata | <code>[Metadata](#module_electron-builder.Metadata)</code> | Deprecated: {tag.description} |
| config | <code>[Config](#module_electron-builder.Config)</code> &#124; <code>string</code> &#124; <code>null</code> |  |
| appMetadata | <code>[Metadata](#module_electron-builder.Metadata)</code> | The same as [application package.json](https://github.com/electron-userland/electron-builder/wiki/Options#AppMetadata).<br><br>Application `package.json` will be still read, but options specified in this object will override. |
| effectiveOptionComputed | <code>callback</code> |  |
| extraMetadata | <code>any</code> |  |
| prepackaged | <code>string</code> |  |


-

<a name="module_electron-builder.PkgOptions"></a>

### `electron-builder.PkgOptions` ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
`pkg` macOS Product Archive Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| scripts | <code>string</code> &#124; <code>null</code> | <code>&quot;build/pkg-scripts&quot;</code> | The scripts directory, relative to `build` (build resources directory). The scripts can be in any language so long as the files are marked executable and have the appropriate shebang indicating the path to the interpreter. Scripts are required to be executable (`chmod +x file`). See: [Scripting in installer packages](http://macinstallers.blogspot.de/2012/07/scripting-in-installer-packages.html). |
| installLocation | <code>string</code> &#124; <code>null</code> | <code>&quot;/Applications&quot;</code> | The install location. |
| identity | <code>string</code> &#124; <code>null</code> |  |  |


-

<a name="module_electron-builder.PlatformSpecificBuildOptions"></a>

### `electron-builder.PlatformSpecificBuildOptions` ⇐ <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[TargetSpecificOptions](Developer-API#module_electron-builder-core.TargetSpecificOptions)</code>  
**Properties**

| Name | Type |
| --- | --- |
| files | <code>Array</code> &#124; <code>string</code> &#124; <code>null</code> | 
| extraFiles | <code>Array</code> &#124; <code>[FilePattern](Developer-API#module_electron-builder-core.FilePattern)</code> &#124; <code>string</code> &#124; <code>null</code> | 
| extraResources | <code>Array</code> &#124; <code>[FilePattern](Developer-API#module_electron-builder-core.FilePattern)</code> &#124; <code>string</code> &#124; <code>null</code> | 
| asarUnpack | <code>Array</code> &#124; <code>string</code> &#124; <code>null</code> | 
| asar | <code>[AsarOptions](Developer-API#module_electron-builder-core.AsarOptions)</code> &#124; <code>boolean</code> &#124; <code>null</code> | 
| target | <code>Array</code> &#124; <code>string</code> &#124; <code>[TargetConfig](Developer-API#module_electron-builder-core.TargetConfig)</code> &#124; <code>null</code> | 
| icon | <code>string</code> &#124; <code>null</code> | 
| fileAssociations | <code>Array</code> &#124; <code>[FileAssociation](#module_electron-builder.FileAssociation)</code> | 
| publish | <code>null</code> &#124; <code>string</code> &#124; <code>[GithubOptions](Developer-API#module_electron-builder-http/out/publishOptions.GithubOptions)</code> &#124; <code>[S3Options](Developer-API#module_electron-builder-http/out/publishOptions.S3Options)</code> &#124; <code>[GenericServerOptions](Developer-API#module_electron-builder-http/out/publishOptions.GenericServerOptions)</code> &#124; <code>[BintrayOptions](Developer-API#module_electron-builder-http/out/publishOptions.BintrayOptions)</code> &#124; <code>Array</code> | 


-

<a name="module_electron-builder.Protocol"></a>

### `electron-builder.Protocol`
URL Protocol Schemes. Protocols to associate the app with. macOS only.

Please note — on macOS [you need to register an `open-url` event handler](http://electron.atom.io/docs/api/app/#event-open-url-macos).

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>string</code> |  | The name. e.g. `IRC server URL`. |
| role | <code>&quot;Editor&quot;</code> &#124; <code>&quot;Viewer&quot;</code> &#124; <code>&quot;Shell&quot;</code> &#124; <code>&quot;None&quot;</code> | <code>Editor</code> | *macOS-only* The app’s role with respect to the type. |
| schemes | <code>Array</code> |  | The schemes. e.g. `["irc", "ircs"]`. |


-

<a name="module_electron-builder.SnapOptions"></a>

### `electron-builder.SnapOptions` ⇐ <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>
[Snap](http://snapcraft.io) Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[LinuxBuildOptions](#module_electron-builder.LinuxBuildOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| confinement | <code>&quot;devmode&quot;</code> &#124; <code>&quot;strict&quot;</code> &#124; <code>&quot;classic&quot;</code> &#124; <code>null</code> | <code>strict</code> | The type of [confinement](https://snapcraft.io/docs/reference/confinement) supported by the snap. |
| summary | <code>string</code> &#124; <code>null</code> |  | The 78 character long summary. Defaults to [productName](#AppMetadata-productName). |
| grade | <code>&quot;devel&quot;</code> &#124; <code>&quot;stable&quot;</code> &#124; <code>null</code> | <code>stable</code> | The quality grade of the snap. It can be either `devel` (i.e. a development version of the snap, so not to be published to the “stable” or “candidate” channels) or “stable” (i.e. a stable release or release candidate, which can be released to all channels). |
| assumes | <code>Array</code> &#124; <code>null</code> |  | The list of features that must be supported by the core in order for this snap to install. |
| stagePackages | <code>Array</code> &#124; <code>null</code> |  | The list of Ubuntu packages to use that are needed to support the `app` part creation. Like `depends` for `deb`. Defaults to `["libnotify4", "libappindicator1", "libxtst6", "libnss3", "libxss1", "fontconfig-config", "gconf2", "libasound2", "pulseaudio"]`.<br><br>If list contains `default`, it will be replaced to default list, so, `["default", "foo"]` can be used to add custom package `foo` in addition to defaults. |
| plugs | <code>Array</code> &#124; <code>null</code> |  | The list of [plugs](https://snapcraft.io/docs/reference/interfaces). Defaults to `["home", "x11", "unity7", "browser-support", "network", "gsettings", "pulseaudio", "opengl"]`.<br><br>If list contains `default`, it will be replaced to default list, so, `["default", "foo"]` can be used to add custom plug `foo` in addition to defaults. |
| ubuntuAppPlatformContent | <code>string</code> &#124; <code>null</code> |  | Specify `ubuntu-app-platform1` to use [ubuntu-app-platform](https://insights.ubuntu.com/2016/11/17/how-to-create-snap-packages-on-qt-applications/). Snap size will be greatly reduced, but it is not recommended for now because "the snaps must be connected before running uitk-gallery for the first time". |


-

<a name="module_electron-builder.SourceRepositoryInfo"></a>

### `electron-builder.SourceRepositoryInfo`
**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Properties**

| Name | Type |
| --- | --- |
| type | <code>string</code> | 
| domain | <code>string</code> | 
| user | <code>string</code> | 
| project | <code>string</code> | 


-

<a name="module_electron-builder.SquirrelWindowsOptions"></a>

### `electron-builder.SquirrelWindowsOptions` ⇐ <code>[WinBuildOptions](#module_electron-builder.WinBuildOptions)</code>
Squirrel.Windows Options.
To use Squirrel.Windows please install `electron-builder-squirrel-windows` dependency. Squirrel.Windows target is maintained, but deprecated. Please use `nsis` instead.

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[WinBuildOptions](#module_electron-builder.WinBuildOptions)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| iconUrl | <code>string</code> &#124; <code>null</code> | A URL to an ICO file to use as the application icon (displayed in Control Panel > Programs and Features). Defaults to the Electron icon.<br><br>Please note — [local icon file url is not accepted](https://github.com/atom/grunt-electron-installer/issues/73), must be https/http.<br><br>If you don't plan to build windows installer, you can omit it. If your project repository is public on GitHub, it will be `https://github.com/${u}/${p}/blob/master/build/icon.ico?raw=true` by default. |
| loadingGif | <code>string</code> &#124; <code>null</code> | The path to a .gif file to display during install. `build/install-spinner.gif` will be used if exists (it is a recommended way to set) (otherwise [default](https://github.com/electron/windows-installer/blob/master/resources/install-spinner.gif)). |
| msi | <code>boolean</code> | Whether to create an MSI installer. Defaults to `false` (MSI is not created). |
| remoteReleases | <code>string</code> &#124; <code>boolean</code> &#124; <code>null</code> | A URL to your existing updates. Or `true` to automatically set to your GitHub repository. If given, these will be downloaded to create delta updates. |
| remoteToken | <code>string</code> &#124; <code>null</code> | Authentication token for remote updates |
| useAppIdAsId | <code>boolean</code> | Use `appId` to identify package instead of `name`. |


-

<a name="module_electron-builder.WinBuildOptions"></a>

### `electron-builder.WinBuildOptions` ⇐ <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>
Windows Specific Options

**Kind**: static interface of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[PlatformSpecificBuildOptions](#module_electron-builder.PlatformSpecificBuildOptions)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| target | <code>null</code> &#124; <code>string</code> &#124; <code>[TargetConfig](Developer-API#module_electron-builder-core.TargetConfig)</code> &#124; <code>Array</code> |  | Target package type: list of `nsis`, `nsis-web` (Web installer), `portable` (portable app without installation), `appx`, `squirrel`, `7z`, `zip`, `tar.xz`, `tar.lz`, `tar.gz`, `tar.bz2`, `dir`. Defaults to `nsis`. AppX package can be built only on Windows 10.<br><br>To use Squirrel.Windows please install `electron-builder-squirrel-windows` dependency. |
| signingHashAlgorithms | <code>Array</code> &#124; <code>null</code> |  | Array of signing algorithms used. Defaults to `['sha1', 'sha256']`<br><br>For AppX `sha256` is always used. |
| icon | <code>string</code> &#124; <code>null</code> | <code>&quot;build/icon.ico&quot;</code> | The path to application icon. |
| legalTrademarks | <code>string</code> &#124; <code>null</code> |  | The trademarks and registered trademarks. |
| certificateFile | <code>string</code> |  | The path to the *.pfx certificate you want to sign with. Please use it only if you cannot use env variable `CSC_LINK` (`WIN_CSC_LINK`) for some reason. Please see [Code Signing](https://github.com/electron-userland/electron-builder/wiki/Code-Signing). |
| certificatePassword | <code>string</code> |  | The password to the certificate provided in `certificateFile`. Please use it only if you cannot use env variable `CSC_KEY_PASSWORD` (`WIN_CSC_KEY_PASSWORD`) for some reason. Please see [Code Signing](https://github.com/electron-userland/electron-builder/wiki/Code-Signing). |
| certificateSubjectName | <code>string</code> |  | The name of the subject of the signing certificate. Required only for EV Code Signing and works only on Windows. |
| certificateSha1 | <code>string</code> |  | The SHA1 hash of the signing certificate. The SHA1 hash is commonly specified when multiple certificates satisfy the criteria specified by the remaining switches. Works only on Windows. |
| rfc3161TimeStampServer | <code>string</code> |  | The URL of the RFC 3161 time stamp server. Defaults to `http://timestamp.comodoca.com/rfc3161`. |
| timeStampServer | <code>string</code> |  | The URL of the time stamp server. Defaults to `http://timestamp.verisign.com/scripts/timstamp.dll`. |
| publisherName | <code>string</code> &#124; <code>Array</code> &#124; <code>null</code> |  | [The publisher name](https://github.com/electron-userland/electron-builder/issues/1187#issuecomment-278972073), exactly as in your code signed certificate. Several names can be provided. Defaults to common name from your code signing certificate. |


-

<a name="module_electron-builder.Packager"></a>

### electron-builder.Packager ⇐ <code>[BuildInfo](#module_electron-builder.BuildInfo)</code>
**Kind**: static class of <code>[electron-builder](#module_electron-builder)</code>  
**Extends**: <code>[BuildInfo](#module_electron-builder.BuildInfo)</code>  

-

<a name="module_electron-builder.build"></a>

### `electron-builder.build(rawOptions)` ⇒ <code>Promise</code>
**Kind**: static method of <code>[electron-builder](#module_electron-builder)</code>  

| Param | Type |
| --- | --- |
| rawOptions | <code>[CliOptions](#module_electron-builder.CliOptions)</code> | 


-

<a name="module_electron-builder.createTargets"></a>

### `electron-builder.createTargets(platforms, type, arch)` ⇒ <code>Map</code>
**Kind**: static method of <code>[electron-builder](#module_electron-builder)</code>  

| Param | Type |
| --- | --- |
| platforms | <code>Array</code> | 
| type | <code>string</code> &#124; <code>null</code> | 
| arch | <code>string</code> &#124; <code>null</code> | 


-

<a name="module_electron-builder-http/out/publishOptions"></a>

## electron-builder-http/out/publishOptions

* [electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)
    * [`.BintrayOptions`](#module_electron-builder-http/out/publishOptions.BintrayOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.GenericServerOptions`](#module_electron-builder-http/out/publishOptions.GenericServerOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.GithubOptions`](#module_electron-builder-http/out/publishOptions.GithubOptions) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.PublishConfiguration`](#module_electron-builder-http/out/publishOptions.PublishConfiguration)
    * [`.S3Options`](#module_electron-builder-http/out/publishOptions.S3Options) ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
    * [`.UpdateInfo`](#module_electron-builder-http/out/publishOptions.UpdateInfo) ⇐ <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code>
    * [`.VersionInfo`](#module_electron-builder-http/out/publishOptions.VersionInfo)
    * [`.githubUrl(options)`](#module_electron-builder-http/out/publishOptions.githubUrl) ⇒ <code>string</code>
    * [`.s3Url(options)`](#module_electron-builder-http/out/publishOptions.s3Url) ⇒ <code>string</code>


-

<a name="module_electron-builder-http/out/publishOptions.BintrayOptions"></a>

### `electron-builder-http/out/publishOptions.BintrayOptions` ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
Bintray options.

**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Extends**: <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| package | <code>string</code> &#124; <code>null</code> |  | The Bintray package name. |
| repo | <code>string</code> &#124; <code>null</code> | <code>&quot;generic&quot;</code> | The Bintray repository name. |
| user | <code>string</code> &#124; <code>null</code> |  | The Bintray user account. Used in cases where the owner is an organization. |


-

<a name="module_electron-builder-http/out/publishOptions.GenericServerOptions"></a>

### `electron-builder-http/out/publishOptions.GenericServerOptions` ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
Generic (any HTTP(S) server) options.

**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Extends**: <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| url | <code>string</code> |  | The base url. e.g. `https://bucket_name.s3.amazonaws.com`. You can use `${os}` (expanded to `mac`, `linux` or `win` according to target platform) and `${arch}` macros. |
| channel | <code>string</code> &#124; <code>null</code> | <code>&quot;latest&quot;</code> | The channel. |


-

<a name="module_electron-builder-http/out/publishOptions.GithubOptions"></a>

### `electron-builder-http/out/publishOptions.GithubOptions` ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
GitHub options.

**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Extends**: <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| repo | <code>string</code> &#124; <code>null</code> |  | The repository name. [Detected automatically](https://github.com/electron-userland/electron-builder/wiki/Publishing-Artifacts#github-repository). |
| vPrefixedTagName | <code>boolean</code> | <code>true</code> | Whether to use `v`-prefixed tag name. |
| host | <code>string</code> &#124; <code>null</code> | <code>&quot;github.com&quot;</code> | The host (including the port if need). |
| protocol | <code>&quot;https&quot;</code> &#124; <code>&quot;http&quot;</code> &#124; <code>null</code> | <code>https</code> | The protocol. GitHub Publisher supports only `https`. |


-

<a name="module_electron-builder-http/out/publishOptions.PublishConfiguration"></a>

### `electron-builder-http/out/publishOptions.PublishConfiguration`
Can be specified in the [config](https://github.com/electron-userland/electron-builder/wiki/Options#configuration-options) or any platform- or target- specific options.

If `GH_TOKEN` is set — defaults to `[{provider: "github"}]`.

If `BT_TOKEN` is set and `GH_TOKEN` is not set — defaults to `[{provider: "bintray"}]`.

**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| provider | <code>&quot;github&quot;</code> &#124; <code>&quot;bintray&quot;</code> &#124; <code>&quot;s3&quot;</code> &#124; <code>&quot;generic&quot;</code> | The provider. |
| owner | <code>string</code> &#124; <code>null</code> | The owner. |
| token | <code>string</code> &#124; <code>null</code> |  |


-

<a name="module_electron-builder-http/out/publishOptions.S3Options"></a>

### `electron-builder-http/out/publishOptions.S3Options` ⇐ <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>
Amazon S3 options. `https` must be used, so, if you use direct Amazon S3 endpoints, format `https://s3.amazonaws.com/bucket_name` [must be used](http://stackoverflow.com/a/11203685/1910191). And do not forget to make files/directories public.

**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Extends**: <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code>  
**See**: [Getting your credentials](http://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-your-credentials.html).  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| bucket | <code>string</code> |  | The bucket name. |
| path | <code>string</code> &#124; <code>null</code> | <code>&quot;/&quot;</code> | The directory path. |
| channel | <code>string</code> &#124; <code>null</code> | <code>&quot;latest&quot;</code> | The channel. |
| acl | <code>&quot;private&quot;</code> &#124; <code>&quot;public-read&quot;</code> &#124; <code>null</code> | <code>public-read</code> | The ACL. |
| storageClass | <code>&quot;STANDARD&quot;</code> &#124; <code>&quot;REDUCED_REDUNDANCY&quot;</code> &#124; <code>&quot;STANDARD_IA&quot;</code> &#124; <code>null</code> | <code>STANDARD</code> | The type of storage to use for the object. |


-

<a name="module_electron-builder-http/out/publishOptions.UpdateInfo"></a>

### `electron-builder-http/out/publishOptions.UpdateInfo` ⇐ <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code>
**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Extends**: <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code>  
**Properties**

| Name | Type |
| --- | --- |
| path | <code>string</code> | 
| githubArtifactName | <code>string</code> &#124; <code>null</code> | 
| sha2 | <code>string</code> | 
| releaseName | <code>string</code> &#124; <code>null</code> | 
| releaseNotes | <code>string</code> &#124; <code>null</code> | 
| releaseDate | <code>string</code> | 


-

<a name="module_electron-builder-http/out/publishOptions.VersionInfo"></a>

### `electron-builder-http/out/publishOptions.VersionInfo`
**Kind**: static interface of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  
**Properties**

| Name | Type |
| --- | --- |
| version | <code>string</code> | 


-

<a name="module_electron-builder-http/out/publishOptions.githubUrl"></a>

### `electron-builder-http/out/publishOptions.githubUrl(options)` ⇒ <code>string</code>
**Kind**: static method of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  

| Param | Type |
| --- | --- |
| options | <code>[GithubOptions](#module_electron-builder-http/out/publishOptions.GithubOptions)</code> | 


-

<a name="module_electron-builder-http/out/publishOptions.s3Url"></a>

### `electron-builder-http/out/publishOptions.s3Url(options)` ⇒ <code>string</code>
**Kind**: static method of <code>[electron-builder-http/out/publishOptions](#module_electron-builder-http/out/publishOptions)</code>  

| Param | Type |
| --- | --- |
| options | <code>[S3Options](#module_electron-builder-http/out/publishOptions.S3Options)</code> | 


-

<a name="module_electron-publish"></a>

## electron-publish

* [electron-publish](#module_electron-publish)
    * [`.PublishContext`](#module_electron-publish.PublishContext)
    * [`.PublishOptions`](#module_electron-publish.PublishOptions)
    * [.HttpPublisher](#module_electron-publish.HttpPublisher) ⇐ <code>[Publisher](#module_electron-publish.Publisher)</code>
        * [`.upload(file, safeArtifactName)`](#module_electron-publish.HttpPublisher+upload) ⇒ <code>Promise</code>
        * [`.uploadData(data, fileName)`](#module_electron-publish.HttpPublisher+uploadData) ⇒ <code>Promise</code>
        * [`.doUpload(fileName, dataLength, requestProcessor, file)`](#module_electron-publish.HttpPublisher+doUpload) ⇒ <code>Promise</code>
        * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
        * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
        * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>
    * [.Publisher](#module_electron-publish.Publisher)
        * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
        * [`.upload(file, safeArtifactName)`](#module_electron-publish.Publisher+upload) ⇒ <code>Promise</code>
        * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
        * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>


-

<a name="module_electron-publish.PublishContext"></a>

### `electron-publish.PublishContext`
**Kind**: static interface of <code>[electron-publish](#module_electron-publish)</code>  
**Properties**

| Name | Type |
| --- | --- |
| cancellationToken | <code>module:electron-builder-http/out/CancellationToken.CancellationToken</code> | 
| progress | <code>module:electron-publish/out/multiProgress.MultiProgress</code> &#124; <code>null</code> | 


-

<a name="module_electron-publish.PublishOptions"></a>

### `electron-publish.PublishOptions`
**Kind**: static interface of <code>[electron-publish](#module_electron-publish)</code>  
**Properties**

| Name | Type |
| --- | --- |
| publish | <code>&quot;onTag&quot;</code> &#124; <code>&quot;onTagOrDraft&quot;</code> &#124; <code>&quot;always&quot;</code> &#124; <code>&quot;never&quot;</code> &#124; <code>null</code> | 
| draft | <code>boolean</code> | 
| prerelease | <code>boolean</code> | 


-

<a name="module_electron-publish.HttpPublisher"></a>

### electron-publish.HttpPublisher ⇐ <code>[Publisher](#module_electron-publish.Publisher)</code>
**Kind**: static class of <code>[electron-publish](#module_electron-publish)</code>  
**Extends**: <code>[Publisher](#module_electron-publish.Publisher)</code>  

* [.HttpPublisher](#module_electron-publish.HttpPublisher) ⇐ <code>[Publisher](#module_electron-publish.Publisher)</code>
    * [`.upload(file, safeArtifactName)`](#module_electron-publish.HttpPublisher+upload) ⇒ <code>Promise</code>
    * [`.uploadData(data, fileName)`](#module_electron-publish.HttpPublisher+uploadData) ⇒ <code>Promise</code>
    * [`.doUpload(fileName, dataLength, requestProcessor, file)`](#module_electron-publish.HttpPublisher+doUpload) ⇒ <code>Promise</code>
    * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
    * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
    * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>


-

<a name="module_electron-publish.HttpPublisher+upload"></a>

#### `httpPublisher.upload(file, safeArtifactName)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  
**Overrides**: <code>[upload](#module_electron-publish.Publisher+upload)</code>  

| Param | Type |
| --- | --- |
| file | <code>string</code> | 
| safeArtifactName | <code>string</code> | 


-

<a name="module_electron-publish.HttpPublisher+uploadData"></a>

#### `httpPublisher.uploadData(data, fileName)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  

| Param | Type |
| --- | --- |
| data | <code>Buffer</code> | 
| fileName | <code>string</code> | 


-

<a name="module_electron-publish.HttpPublisher+doUpload"></a>

#### `httpPublisher.doUpload(fileName, dataLength, requestProcessor, file)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| fileName | <code>string</code> | 
| dataLength | <code>number</code> | 
| requestProcessor | <code>callback</code> | 
| file | <code>string</code> | 


-

<a name="module_electron-publish.Publisher+toString"></a>

#### `httpPublisher.toString()` ⇒ <code>string</code>
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  

-

<a name="module_electron-publish.Publisher+createProgressBar"></a>

#### `httpPublisher.createProgressBar(fileName, fileStat)` ⇒
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| fileName | <code>string</code> | 
| fileStat | <code>module:fs.Stats</code> | 


-

<a name="module_electron-publish.Publisher+createReadStreamAndProgressBar"></a>

#### `httpPublisher.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)` ⇒ <code>NodeJS:ReadableStream</code>
**Kind**: instance method of <code>[HttpPublisher](#module_electron-publish.HttpPublisher)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| file | <code>string</code> | 
| fileStat | <code>module:fs.Stats</code> | 
| progressBar | <code>module:progress-ex.default</code> &#124; <code>null</code> | 
| reject | <code>callback</code> | 


-

<a name="module_electron-publish.Publisher"></a>

### electron-publish.Publisher
**Kind**: static class of <code>[electron-publish](#module_electron-publish)</code>  

* [.Publisher](#module_electron-publish.Publisher)
    * [`.toString()`](#module_electron-publish.Publisher+toString) ⇒ <code>string</code>
    * [`.upload(file, safeArtifactName)`](#module_electron-publish.Publisher+upload) ⇒ <code>Promise</code>
    * [`.createProgressBar(fileName, fileStat)`](#module_electron-publish.Publisher+createProgressBar) ⇒
    * [`.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)`](#module_electron-publish.Publisher+createReadStreamAndProgressBar) ⇒ <code>NodeJS:ReadableStream</code>


-

<a name="module_electron-publish.Publisher+toString"></a>

#### `publisher.toString()` ⇒ <code>string</code>
**Kind**: instance method of <code>[Publisher](#module_electron-publish.Publisher)</code>  

-

<a name="module_electron-publish.Publisher+upload"></a>

#### `publisher.upload(file, safeArtifactName)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[Publisher](#module_electron-publish.Publisher)</code>  

| Param | Type |
| --- | --- |
| file | <code>string</code> | 
| safeArtifactName | <code>string</code> | 


-

<a name="module_electron-publish.Publisher+createProgressBar"></a>

#### `publisher.createProgressBar(fileName, fileStat)` ⇒
**Kind**: instance method of <code>[Publisher](#module_electron-publish.Publisher)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| fileName | <code>string</code> | 
| fileStat | <code>module:fs.Stats</code> | 


-

<a name="module_electron-publish.Publisher+createReadStreamAndProgressBar"></a>

#### `publisher.createReadStreamAndProgressBar(file, fileStat, progressBar, reject)` ⇒ <code>NodeJS:ReadableStream</code>
**Kind**: instance method of <code>[Publisher](#module_electron-publish.Publisher)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| file | <code>string</code> | 
| fileStat | <code>module:fs.Stats</code> | 
| progressBar | <code>module:progress-ex.default</code> &#124; <code>null</code> | 
| reject | <code>callback</code> | 


-

<a name="module_electron-updater/out/api"></a>

## electron-updater/out/api

* [electron-updater/out/api](#module_electron-updater/out/api)
    * [`.FileInfo`](#module_electron-updater/out/api.FileInfo)
    * [`.UpdateCheckResult`](#module_electron-updater/out/api.UpdateCheckResult)
    * [.Provider](#module_electron-updater/out/api.Provider)
        * [`.getLatestVersion()`](#module_electron-updater/out/api.Provider+getLatestVersion) ⇒ <code>Promise</code>
        * [`.setRequestHeaders(value)`](#module_electron-updater/out/api.Provider+setRequestHeaders)
        * [`.getUpdateFile(versionInfo)`](#module_electron-updater/out/api.Provider+getUpdateFile) ⇒ <code>Promise</code>
    * [.UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)
        * [`.progress(handler)`](#module_electron-updater/out/api.UpdaterSignal+progress)
        * [`.updateCancelled(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateCancelled)
        * [`.updateDownloaded(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateDownloaded)
    * [`.getChannelFilename(channel)`](#module_electron-updater/out/api.getChannelFilename) ⇒ <code>string</code>
    * [`.getCurrentPlatform()`](#module_electron-updater/out/api.getCurrentPlatform) ⇒ <code>any</code>
    * [`.getCustomChannelName(channel)`](#module_electron-updater/out/api.getCustomChannelName) ⇒ <code>string</code>
    * [`.getDefaultChannelName()`](#module_electron-updater/out/api.getDefaultChannelName) ⇒ <code>string</code>


-

<a name="module_electron-updater/out/api.FileInfo"></a>

### `electron-updater/out/api.FileInfo`
**Kind**: static interface of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  
**Properties**

| Name | Type |
| --- | --- |
| name | <code>string</code> | 
| url | <code>string</code> | 
| sha2 | <code>string</code> | 


-

<a name="module_electron-updater/out/api.UpdateCheckResult"></a>

### `electron-updater/out/api.UpdateCheckResult`
**Kind**: static interface of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  
**Properties**

| Name | Type |
| --- | --- |
| versionInfo | <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code> | 
| fileInfo | <code>[FileInfo](#module_electron-updater/out/api.FileInfo)</code> | 
| downloadPromise | <code>Promise</code> &#124; <code>null</code> | 
| cancellationToken | <code>module:electron-builder-http/out/CancellationToken.CancellationToken</code> | 


-

<a name="module_electron-updater/out/api.Provider"></a>

### electron-updater/out/api.Provider
**Kind**: static class of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

* [.Provider](#module_electron-updater/out/api.Provider)
    * [`.getLatestVersion()`](#module_electron-updater/out/api.Provider+getLatestVersion) ⇒ <code>Promise</code>
    * [`.setRequestHeaders(value)`](#module_electron-updater/out/api.Provider+setRequestHeaders)
    * [`.getUpdateFile(versionInfo)`](#module_electron-updater/out/api.Provider+getUpdateFile) ⇒ <code>Promise</code>


-

<a name="module_electron-updater/out/api.Provider+getLatestVersion"></a>

#### `provider.getLatestVersion()` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[Provider](#module_electron-updater/out/api.Provider)</code>  

-

<a name="module_electron-updater/out/api.Provider+setRequestHeaders"></a>

#### `provider.setRequestHeaders(value)`
**Kind**: instance method of <code>[Provider](#module_electron-updater/out/api.Provider)</code>  

| Param | Type |
| --- | --- |
| value | <code>module:electron-builder-http.RequestHeaders</code> &#124; <code>null</code> | 


-

<a name="module_electron-updater/out/api.Provider+getUpdateFile"></a>

#### `provider.getUpdateFile(versionInfo)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[Provider](#module_electron-updater/out/api.Provider)</code>  

| Param | Type |
| --- | --- |
| versionInfo | <code>module:electron-updater/out/api.T</code> | 


-

<a name="module_electron-updater/out/api.UpdaterSignal"></a>

### electron-updater/out/api.UpdaterSignal
**Kind**: static class of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

* [.UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)
    * [`.progress(handler)`](#module_electron-updater/out/api.UpdaterSignal+progress)
    * [`.updateCancelled(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateCancelled)
    * [`.updateDownloaded(handler)`](#module_electron-updater/out/api.UpdaterSignal+updateDownloaded)


-

<a name="module_electron-updater/out/api.UpdaterSignal+progress"></a>

#### `updaterSignal.progress(handler)`
**Kind**: instance method of <code>[UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)</code>  

| Param | Type |
| --- | --- |
| handler | <code>callback</code> | 


-

<a name="module_electron-updater/out/api.UpdaterSignal+updateCancelled"></a>

#### `updaterSignal.updateCancelled(handler)`
**Kind**: instance method of <code>[UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)</code>  

| Param | Type |
| --- | --- |
| handler | <code>callback</code> | 


-

<a name="module_electron-updater/out/api.UpdaterSignal+updateDownloaded"></a>

#### `updaterSignal.updateDownloaded(handler)`
**Kind**: instance method of <code>[UpdaterSignal](#module_electron-updater/out/api.UpdaterSignal)</code>  

| Param | Type |
| --- | --- |
| handler | <code>callback</code> | 


-

<a name="module_electron-updater/out/api.getChannelFilename"></a>

### `electron-updater/out/api.getChannelFilename(channel)` ⇒ <code>string</code>
**Kind**: static method of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

| Param | Type |
| --- | --- |
| channel | <code>string</code> | 


-

<a name="module_electron-updater/out/api.getCurrentPlatform"></a>

### `electron-updater/out/api.getCurrentPlatform()` ⇒ <code>any</code>
**Kind**: static method of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

-

<a name="module_electron-updater/out/api.getCustomChannelName"></a>

### `electron-updater/out/api.getCustomChannelName(channel)` ⇒ <code>string</code>
**Kind**: static method of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

| Param | Type |
| --- | --- |
| channel | <code>string</code> | 


-

<a name="module_electron-updater/out/api.getDefaultChannelName"></a>

### `electron-updater/out/api.getDefaultChannelName()` ⇒ <code>string</code>
**Kind**: static method of <code>[electron-updater/out/api](#module_electron-updater/out/api)</code>  

-

<a name="module_electron-updater"></a>

## electron-updater

-

<a name="module_electron-updater.autoUpdater"></a>

### `electron-updater.autoUpdater` : <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>
**Kind**: static constant of <code>[electron-updater](#module_electron-updater)</code>  

-

<a name="module_electron-updater/out/AppUpdater"></a>

## electron-updater/out/AppUpdater

* [electron-updater/out/AppUpdater](#module_electron-updater/out/AppUpdater)
    * [`.Logger`](#module_electron-updater/out/AppUpdater.Logger)
        * [`.error(message)`](#module_electron-updater/out/AppUpdater.Logger+error)
        * [`.info(message)`](#module_electron-updater/out/AppUpdater.Logger+info)
        * [`.warn(message)`](#module_electron-updater/out/AppUpdater.Logger+warn)
    * [.AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater) ⇐ <code>internal:EventEmitter</code>
        * [`.checkForUpdates()`](#module_electron-updater/out/AppUpdater.AppUpdater+checkForUpdates) ⇒ <code>Promise</code>
        * [`.downloadUpdate(cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+downloadUpdate) ⇒ <code>Promise</code>
        * [`.getFeedURL()`](#module_electron-updater/out/AppUpdater.AppUpdater+getFeedURL) ⇒
        * [`.setFeedURL(options)`](#module_electron-updater/out/AppUpdater.AppUpdater+setFeedURL)
        * [`.loadUpdateConfig()`](#module_electron-updater/out/AppUpdater.AppUpdater+loadUpdateConfig) ⇒ <code>Promise</code>
        * [`.quitAndInstall()`](#module_electron-updater/out/AppUpdater.AppUpdater+quitAndInstall)
        * [`.dispatchError(e)`](#module_electron-updater/out/AppUpdater.AppUpdater+dispatchError)
        * [`.doDownloadUpdate(versionInfo, fileInfo, cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+doDownloadUpdate) ⇒ <code>Promise</code>
        * [`.onUpdateAvailable(versionInfo, fileInfo)`](#module_electron-updater/out/AppUpdater.AppUpdater+onUpdateAvailable)


-

<a name="module_electron-updater/out/AppUpdater.Logger"></a>

### `electron-updater/out/AppUpdater.Logger`
**Kind**: static interface of <code>[electron-updater/out/AppUpdater](#module_electron-updater/out/AppUpdater)</code>  

* [`.Logger`](#module_electron-updater/out/AppUpdater.Logger)
    * [`.error(message)`](#module_electron-updater/out/AppUpdater.Logger+error)
    * [`.info(message)`](#module_electron-updater/out/AppUpdater.Logger+info)
    * [`.warn(message)`](#module_electron-updater/out/AppUpdater.Logger+warn)


-

<a name="module_electron-updater/out/AppUpdater.Logger+error"></a>

#### `logger.error(message)`
**Kind**: instance method of <code>[Logger](#module_electron-updater/out/AppUpdater.Logger)</code>  

| Param | Type |
| --- | --- |
| message | <code>any</code> | 


-

<a name="module_electron-updater/out/AppUpdater.Logger+info"></a>

#### `logger.info(message)`
**Kind**: instance method of <code>[Logger](#module_electron-updater/out/AppUpdater.Logger)</code>  

| Param | Type |
| --- | --- |
| message | <code>any</code> | 


-

<a name="module_electron-updater/out/AppUpdater.Logger+warn"></a>

#### `logger.warn(message)`
**Kind**: instance method of <code>[Logger](#module_electron-updater/out/AppUpdater.Logger)</code>  

| Param | Type |
| --- | --- |
| message | <code>any</code> | 


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater"></a>

### electron-updater/out/AppUpdater.AppUpdater ⇐ <code>internal:EventEmitter</code>
**Kind**: static class of <code>[electron-updater/out/AppUpdater](#module_electron-updater/out/AppUpdater)</code>  
**Extends**: <code>internal:EventEmitter</code>  

* [.AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater) ⇐ <code>internal:EventEmitter</code>
    * [`.checkForUpdates()`](#module_electron-updater/out/AppUpdater.AppUpdater+checkForUpdates) ⇒ <code>Promise</code>
    * [`.downloadUpdate(cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+downloadUpdate) ⇒ <code>Promise</code>
    * [`.getFeedURL()`](#module_electron-updater/out/AppUpdater.AppUpdater+getFeedURL) ⇒
    * [`.setFeedURL(options)`](#module_electron-updater/out/AppUpdater.AppUpdater+setFeedURL)
    * [`.loadUpdateConfig()`](#module_electron-updater/out/AppUpdater.AppUpdater+loadUpdateConfig) ⇒ <code>Promise</code>
    * [`.quitAndInstall()`](#module_electron-updater/out/AppUpdater.AppUpdater+quitAndInstall)
    * [`.dispatchError(e)`](#module_electron-updater/out/AppUpdater.AppUpdater+dispatchError)
    * [`.doDownloadUpdate(versionInfo, fileInfo, cancellationToken)`](#module_electron-updater/out/AppUpdater.AppUpdater+doDownloadUpdate) ⇒ <code>Promise</code>
    * [`.onUpdateAvailable(versionInfo, fileInfo)`](#module_electron-updater/out/AppUpdater.AppUpdater+onUpdateAvailable)


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+checkForUpdates"></a>

#### `appUpdater.checkForUpdates()` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  

-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+downloadUpdate"></a>

#### `appUpdater.downloadUpdate(cancellationToken)` ⇒ <code>Promise</code>
Start downloading update manually. You can use this method if `autoDownload` option is set to `false`.

**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  
**Returns**: <code>Promise</code> - Path to downloaded file.  

| Param | Type |
| --- | --- |
| cancellationToken | <code>module:electron-builder-http/out/CancellationToken.CancellationToken</code> | 


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+getFeedURL"></a>

#### `appUpdater.getFeedURL()` ⇒
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  

-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+setFeedURL"></a>

#### `appUpdater.setFeedURL(options)`
Configure update provider. If value is `string`, [GenericServerOptions](#module_electron-builder-http/out/publishOptions.GenericServerOptions) will be set with value as `url`.

**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>[PublishConfiguration](#module_electron-builder-http/out/publishOptions.PublishConfiguration)</code> &#124; <code>[GenericServerOptions](#module_electron-builder-http/out/publishOptions.GenericServerOptions)</code> &#124; <code>[S3Options](#module_electron-builder-http/out/publishOptions.S3Options)</code> &#124; <code>[BintrayOptions](#module_electron-builder-http/out/publishOptions.BintrayOptions)</code> &#124; <code>[GithubOptions](#module_electron-builder-http/out/publishOptions.GithubOptions)</code> &#124; <code>string</code> | If you want to override configuration in the `app-update.yml`. |


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+loadUpdateConfig"></a>

#### `appUpdater.loadUpdateConfig()` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  

-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+quitAndInstall"></a>

#### `appUpdater.quitAndInstall()`
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  

-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+dispatchError"></a>

#### `appUpdater.dispatchError(e)`
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| e | <code>Error</code> | 


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+doDownloadUpdate"></a>

#### `appUpdater.doDownloadUpdate(versionInfo, fileInfo, cancellationToken)` ⇒ <code>Promise</code>
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| versionInfo | <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code> | 
| fileInfo | <code>[FileInfo](#module_electron-updater/out/api.FileInfo)</code> | 
| cancellationToken | <code>module:electron-builder-http/out/CancellationToken.CancellationToken</code> | 


-

<a name="module_electron-updater/out/AppUpdater.AppUpdater+onUpdateAvailable"></a>

#### `appUpdater.onUpdateAvailable(versionInfo, fileInfo)`
**Kind**: instance method of <code>[AppUpdater](#module_electron-updater/out/AppUpdater.AppUpdater)</code>  
**Access**: protected  

| Param | Type |
| --- | --- |
| versionInfo | <code>[VersionInfo](#module_electron-builder-http/out/publishOptions.VersionInfo)</code> | 
| fileInfo | <code>[FileInfo](#module_electron-updater/out/api.FileInfo)</code> | 


-


<!-- end of generated block -->