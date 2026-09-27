> [!TIP]
> How can I customize the configuration ( mpv.conf ) and keybindings menus ( input.conf ) so that they remain unaffected when overwriting files during a version update?
## Custom Configuration (mpv.conf)
> - To ensure custom settings remain intact when updating the configuration file, you need a way to modify configurations without altering the original `mpv.conf` or specific `script-opts/xxx.conf` files.
> - [Related issue](https://github.com/akFace/mpv.config/issues/19); the solution is as follows:
1. Create a new file in the same directory as `mpv.conf` and name it `custom-opts.conf`.
2. Edit `mpv.conf` and add the line: `include = "~~/custom-opts.conf"`
3. Edit the `custom-opts.conf` file.
Add your custom settings, for example:
```
# Default startup volume
volume=80
# Modify default modernz configuration
script-opts-append = modernz-layout=mini
script-opts-append = "modernz-seekbarfg_color=#cd0b9b"
script-opts-append = "modernz-seekbarbg_color=#077d55"
```
- This allows you to change modernZ settings; for instance, `script-opts-append = modernz-layout=mini` changes the `layout` value defined in `modernz.conf`.
- Syntax: `script-opts-append = <script>-<script_option>=<value>`. This enables you to modify values ​​for any configuration within the `script-opts/` folder.
- Another example: `script-opts-append = uosc_danmaku-fontsize=40` modifies the `fontsize` value in `uosc_danmaku.conf`.
## Custom Keybindings/Menus (input.conf)
> - The solution is as follows:
1. To add or modify keybindings or menu items, create a new file named `custom-input.conf` in the same directory as `input.conf`. Add or edit your keybindings and menu items there, using the same syntax as `input.conf`. 
2. After making changes, right-click within the player and select **Tools > Merge Custom Shortcuts/Menus**; restart the player for the changes to take effect.
3. The purpose of this approach is to avoid having your custom additions or modifications overwritten during an update, which would happen if you edited `input.conf` directly.

### Some Tips
> [Issue #19](https://github.com/akFace/mpv.config/issues/19#issuecomment-5856332146) How do I remove existing menu items and keybindings? Without directly editing `input.conf`, there is no way to comment them out.