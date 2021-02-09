To navigate to the end of the page you should type
<kbd>Meta</kbd>-<kbd>></kbd>.

OK, this is getting a bit *Meta*... I mean, your keyboard probably
doesn’t actually have a Meta key on it.  Nevertheless if you try
<kbd>Alt</kbd>-<kbd>></kbd> (that’s <kbd>Alt</kbd> and <kbd>Shift</kbd> and <kbd>.</kbd>
all pressed together at the same time, otherwise known as a “keyboard chord”)
then you should see the cursor move to the end of the file.

Similarly, <kbd>Alt</kbd>-<kbd><</kbd> should move you to
the beginning.

So why did I say <kbd>Meta</kbd>?  Well, to make a long story short,
Emacs is *old* — so old that the keyboards *did* have Meta keys on
them back when it was created.

Anyway, <kbd>Meta</kbd>-<kbd>x</kbd> (or <kbd>M</kbd>-<kbd>x</kbd> for
short) is your entry-point to a whole world of interactive functions
that come with Emacs (and also many that don’t!).  I’ll leave my
introduction to Emacs keys there, stopping with a few choice examples:

| key                                                         | meaning                                                      |
| -----------                                                 | -----------                                                  |
| <kbd>M</kbd>-<kbd>x</kbd> help-with-tutorial <kbd>RET</kbd> | Start a helpful tutorial with lots more guidance             |
| <kbd>C</kbd>-<kbd>g</kbd>                                   | Stop entering a command (<kbd>C</kbd> stands for Control)    |
| <kbd>C</kbd>-<kbd>x</kbd>  <kbd>C</kbd>-<kbd>s</kbd>        | Save                                                         |
| <kbd>C</kbd>-<kbd>x</kbd>  <kbd>C</kbd>-<kbd>c</kbd>        | Quit                                                         |
| <kbd>C</kbd>-<kbd>k</kbd>                                   | Cut text                                                     |
| <kbd>C</kbd>-<kbd>y</kbd>                                   | Paste text                                                   |
| <kbd>C</kbd>-<kbd>n</kbd>                                   | Next line                                                    |
| <kbd>C</kbd>-<kbd>p</kbd>                                   | Previous line                                                |
| <kbd>C</kbd>-<kbd>n</kbd>                                   | Next line                                                    |
| <kbd>C</kbd>-<kbd>f</kbd>                                   | Move forward                                                 |
| <kbd>C</kbd>-<kbd>b</kbd>                                   | Move backward                                                |
| <kbd>M</kbd>-<kbd>f</kbd>                                   | Move forward one word                                        |
| <kbd>M</kbd>-<kbd>b</kbd>                                   | Move backward one word                                       |
| <kbd>C</kbd>-<kbd>v</kbd>                                   | Scroll up                                                    |
| <kbd>M</kbd>-<kbd>v</kbd>                                   | Scroll down                                                  |
| <kbd>C</kbd>-<kbd>Space</kbd>                               | Place a mark (you can then move the cursor to mark a region) |
| <kbd>M</kbd>-<kbd>w</kbd>                                   | Copy the marked region                                       |
| <kbd>C</kbd>-<kbd>w</kbd>                                   | Cut the marked region                                        |
| <kbd>C</kbd>-<kbd>g</kbd> <kbd>C</kbd>-<kbd>g</kbd>         | Clears the marked region                                     |
| <kbd>C</kbd>-<kbd>x</kbd> <kbd>C</kbd>-<kbd>f</kbd>         | Open a file                                                  |
| <kbd>C</kbd>-<kbd>x</kbd> <kbd>2</kbd>                      | Split the window in two                                      |
| <kbd>C</kbd>-<kbd>x</kbd> <kbd>o</kbd>                      | Move the cursor to the other window                          |
| <kbd>C</kbd>-<kbd>x</kbd> <kbd>1</kbd>                      | Remove other windows                                         |
| <kbd>C</kbd>-<kbd>x</kbd> <kbd>b</kbd>                      | Switch to a different buffer, prompted by name               |

(By the way, Doom Emacs has a rather different set of bindings, so if you’re using that, you can ignore most of what I just said!)

**Anyway, now that you’re finished reading this file you can switch back to the [Home.org](https://github.com/PeeragogyLabs/PeeragogyORG/wiki) file.**
