# 下载
在 [Godot 官网](https://godotengine.org)中下载本项目所用的相同版本（见 **README.md** ），其中 *Standard* 版与 *Mono* 版皆可，后者可以写 C#，根据自己的需求决定。亦可以选择在 **Steam** 中下载安装 **Godot**，这样不需要额外下载编译模块，但可能只能下载到最新稳定版。

准确地说，**Godot** 并不需要「安装」，在官网下载后，将压缩包中的内容解压到一个文件夹里面，直接打开就能用了。

# 设置
## 语言设置
![](https://s1.ax1x.com/2022/07/30/viNePS.png)
打开 **Godot** 后，首先可以按照上图进行语言设置。然后你需要下载本项目的源代码，可以用```git clone```，也可以直接下载并解压至单独的文件夹，然后在上图中选择「导入」，将本项目导入至 **Godot** 并打开。

## 2D 编辑器设置
打开之后，首先我**强烈推荐**修改一个**编辑器设置**：主菜单 → 编辑器 → 编辑器设置 → 常规 → Editors → 2d →
![](https://s1.ax1x.com/2022/07/30/viN8aV.png)
关闭 *Constrain Editor View*，否则会对 2D 界面的关卡制作等活动带来很大的麻烦。

## 导出设置
接下来是导出相关的设置，如果你之前是从 **Steam** 下载安装的 **Godot**，可以跳过这部分内容。依次从主菜单选择：项目 → 导出：

一般来说 **Godot** 会提示你还没有下载安装编译模块，你可以选择直接在这个界面下载，不过在这里的下载速度时快时慢，如果你很不幸遇到了特别慢的情况，可以移步[官网下载页面](https://godotengine.org/download)找到你所使用的对应版本的编译模块并下载：
![](https://s1.ax1x.com/2022/07/30/viNqzQ.png)
下载完成后可以在 **Godot** 中选择从文件安装。

除此之外，我还推荐你下载一个 **rcedit**，用于编译 Win 程序时修改图标，详见：https://github.com/electron/rcedit

下载完后，需要在 主菜单 → 编辑器 → 编辑器设置 → 常规 → Export → Windows → Rcedit 指定该工具的路径：
![](https://s1.ax1x.com/2022/07/30/viU9iT.png)

最后，关于导出 **Android** 平台的相关设置，可查阅[官方文档](https://docs.godotengine.org/zh_CN/latest/tutorials/export/exporting_for_android.html)，有非常详细的说明。