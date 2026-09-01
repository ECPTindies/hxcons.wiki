| Function | Usage |
|:---------|:-----|
| `setApplyTitle(value: String)` | To name application files. |
| `setApplyVersion(value: String)` | To set application's version. |
| `setSrcMainClass(value: String)` | The name of the class to be executed when the app starts. |
| `addSourceDir(value: String)` | The app's source code directory. You can configure multiple folders. |
| `addAsset(asset: AddAssetsParam = {path: String, ?rename: String, ?include: Array<String>, ?embed: Bool})` | The app's asset directory. You can configure multiple folders. |
| `addAssetDirs(list: Array<AddAssetsParam>)` | This is the same as above, but it can be configured as an array. |
| `setDebug(value: Bool)` | Settings for building the application in debug mode. |
| `setConsole(value: Bool)` | A setting to display the console while the app is running. |
| `addDefine(id: String)` | Configuration of the define macro. |
| `setDefine(param: DefineParam = {id: String, ?value: Dynamic})` | Same as above, but you can set a value. You can also leave it blank. |

I don't have time right now, so I'll write later!!!!!