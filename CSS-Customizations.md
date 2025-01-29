This is a list of some popular CSS customizations for Glowing Bear. You can use them by copying and pasting them into the "Custom CSS" box in the settings.
## Change global font

If you want to use the excellent Lato font everywhere, add
```css
@import url('https://fonts.googleapis.com/css?family=Lato');

body { font-family: 'Lato', sans-serif; }
```

## More spacious theme

To increase spacing, use
```css
tr.bufferline { line-height: 1.4; }
```

## Disable readmarker

If you don't like the readmarker, kill it with
```css
#readmarker { display:none; }
```

## Suppress repeated prefix

When there are several contiguous messages from the same user, this replaces the username with a `↪` on all but the first [ [source](https://github.com/glowing-bear/glowing-bear/pull/605#issuecomment-254647847) ]

```css
.repeated-prefix span {
    position: relative;
    left: -1000px;
}

.repeated-prefix span.hidden-bracket {
    position: absolute;
    left: -1000px;
}

.repeated-prefix span:nth-last-of-type(2):after {
    content:"↪";
    position: relative;
    left: 1000px;
}

.repeated-prefix span.highlight {
    position: initial;
    left: initial;
}

.repeated-prefix span.hidden-bracket:after,
.repeated-prefix span.highlight:after {
    content: initial;
    position: initial;
    left: initial;
}
```

## Suppress hiding of buffer list in mobile layout
If you use Glowing Bear in a narrow window on the desktop, you may end up with the mobile layout. If you want to keep the buffer list visible, this works: [ [source](https://github.com/glowing-bear/glowing-bear/issues/869#issuecomment-260630693) ]

```css
#sidebar[data-state=hidden] {
    transform: translate(0,0);
    -webkit-transform: translate(0,0);
}

.content[sidebar-state=hidden] #bufferlines,
.content[sidebar-state=hidden] .footer {
    margin-left: 200px;
}
```

## Hide/Remove "Show \<Item\>" Button
If you never want to have the option to open an embedded item, you can disable it with:
```css
#bufferlines .btn {visibility: hidden; height: 0px;}
```

## Change video embed width
If you find vertical-videos embed overly tall, they can be changed to better fit your screen. Values dependent on display resolution and browser zoom. These work alright with 1920x1080 at 140%. If you go too small, the fullscreen button might get squished out:
```css
#bufferlines video.embed {height: 350px; width: 600px;}
```

## Larger input bar

If you need more space to type, enlarge the input bar.  The values here provides space for about 3 lines with the default settings. Replace `60px` by a value of your choosing to customize further.
```css
#sendMessage {
    height: 60px;
    padding-top: 1px;
    padding-bottom: 1px;
}
#bufferlines {
    padding-top: 60px; /* topbar */
    bottom: 60px;      /* input bar */
}
.footer {
    height: 60px;
}
```

## Firefox: no break in the middle of words

Firefox has trouble with breaking words correctly and will break in the middle of the word. If you want to avoid this at the cost of _rarely_ having a horizontal scroll bar, this is how to do it.
```css
td.message {
    word-break: normal;
}
```

## Move bufferlist (sidebar) to the right

This one is just a quick hack and could likely benefit from improvement. It's only tested on the desktop layout.
```css
#sidebar, #sidebar[data-state=visible]
  { left:inherit; right: 0px !important; }
.content #bufferlines,
.content[sidebar-state="visible"] #bufferlines
  { margin-left: 0px!important; margin-right: 300px !important; }
#nicklist { right: 200px; }
#topbar .title { left: 110px !important; }
.content[sidebar-state=visible] .footer
  { margin-right: 300px !important; padding-left: 0px}
@media(min-width: 1400px) {
  .content[sidebar-state="visible"] #bufferlines,
  .content[sidebar-state=visible] .footer
  { margin-right: 345px!important; }
}
```

## Prevent backticks from formatting text as code

This will make `code blocks` created by backticks appear identical to the plain text equivalent.
```css
.message .hidden-bracket {
  position: static;
}

code {
  padding: 0px;
  border: none;
  font-size: 100%;
  font-family: inherit;
  color: inherit;
  background-color: inherit;
}
```

## Ellipse long nicknames

This will ellipse nicknames long enough to overflow:

```css
#nicklist li,
#nicklist a {
    display: block;
    overflow: hidden;
    text-overflow: ellipsis;
}
```