# Examples

## Preview quickfix error in popup window

Very simple `ftplugin` for the `quickfix` window to preview the file with the quickfix item under the cursor in a popup window. Video can be found [here](https://asciinema.org/a/265817), Plugin: [vim-qf-preview](https://github.com/bfrg/vim-qf-preview).

Key mappings for popup window:
- `Ctrl-J` and `Ctrl-K` scrolls popup window down and up
- `gg` jumps to first line
- `G` jumps to bottom
- `x` (or any cursor movement): closes popup window

**Screenshot**
<dl>
<p align="center">
<img src="https://user-images.githubusercontent.com/6266600/64166855-3db8d000-ce48-11e9-87ac-5773d201e11c.png" width="480"/>
</p>
</dl>

## Fuzzy finder tool in popup window

An efficient fuzzy finder that helps to locate files, buffers, mrus, gtags, etc., on the fly.   
Plugin: [LeaderF](https://github.com/Yggdroot/LeaderF).

Usage: `:Leaderf file --popup`  

Key mappings for popup window:
- `Ctrl-J`, `Ctrl-K`: scrolls down and up in the search window
- `Ctrl-P`: preview the result
- `Ctrl-Down`, `Ctrl-Up`: scrolls down and up in preview window
- `<CR>`: accept the result

**Screenshot**

![LeaderF](https://github.com/Yggdroot/Images/blob/master/leaderf/leaderf_file.gif)

## vim-quickui

![](https://skywind3000.github.io/images/p/quickui/context2.png) provides a rich set of TUI widgets for vim 8.2, including

- a well designed menu: 

![](https://skywind3000.github.io/images/p/quickui/screenshot.gif)

- a carefully colored listbox: 

![](https://skywind3000.github.io/images/p/quickui/listbox.png)

- a preview window to peek definitions:

![](https://skywind3000.github.io/images/p/quickui/preview.png)

- a context menu to organize lsp actions:

![](https://skywind3000.github.io/images/p/quickui/context2.png)

- with different colorschemes and borders:

![](https://skywind3000.github.io/images/p/quickui/colors.png)