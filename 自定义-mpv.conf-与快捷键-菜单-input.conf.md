> [!TIP]
> 如何自定义配置（mpv.conf）与快捷键 菜单（input.conf），在更新版本时直接覆盖不受影响？
## 自定义配置（mpv.conf）
> - 为了达到在更新版本时直接覆盖不受影响，需要在不修改 mpv.conf 和任意`script-opts/xxx.conf` 的配置项的情况下改变其中的内容
> - [相关 issue](https://github.com/akFace/mpv.config/issues/19)， 方案如下：
1. 在 mpv.conf 同目录下创建文件并重命名为：custom-opts.conf
2. 编辑 mpv.conf 配置，然后写入 `include = "~~/custom-opts.conf"`
3. 编辑 custom-opts.conf 文件
写入需要自定义的内容，例如：
```
# 启动默认声音大小
volume=80
# 修改默认 modernz 配置
script-opts-append = modernz-layout=mini
script-opts-append = modernz-seekbarfg_color=cd0b9b
script-opts-append = modernz-seekbarbg_color=077d55
```
- 这样就可以改变modernZ的配置：`script-opts-append = modernz-layout=mini` 就是改变 modernz.conf 中 layout 的值
- 语法：`script-opts-append = <脚本>-<脚本的选项>=<值> `  这样可以修改 script-opts/文件夹下任何配置的值
- 再比如：`script-opts-append = uosc_danmaku-fontsize=40`  这个就修改了 `uosc_danmaku.conf` 配置中的 fontsize 的值

## 自定义快捷键/菜单（input.conf）
> - 方案如下：
1. 若要增加或者修改快捷键/菜单，请在 input.conf 文件同目录下，新建文件并重命名为：custom-input.conf，然后在里边增加或修改快捷键/菜单，写法和 input.conf 保持一致。
2. 修改完后请在播放器中，按右键：工具 > 合并自定义快捷键/菜单  合并后重启播放器生效
3. 这样做的目的是避免直接修改 input.conf 导致更新覆盖，丢失了自己新增/修改的内容。