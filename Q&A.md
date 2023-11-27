Welcome to the dwm-dotfiles wiki!

<h5>How to install?</h5>
<p> cd into .config/dwm direcotry,</p>
<p>run $ make && sudo make clean install</p>

Q&A:

<h4> How do i contribute?</h4> <p>I haven't set the xwallpaper to be started automatically yet. If you want to help, feel free to. Any help appreciated.</p>

<p>Win + Return does nothing! </p>
<p>This is the problem with your graphics card, my config uses Kitty terminal which requires OpenGL 3.3 to run. If you're using an old laptop (for example, Thinkpad) you can use Alacritty instead.
<p>Modify the    static const char *termcmd[]  = { "kitty", NULL };   in .config/dwm/config.h to alacritty / any other terminal and recompile dwm sources.</p>
<p>The status bar icons are gibberish!</p>
<p>Download the fira code nerd font.</p>