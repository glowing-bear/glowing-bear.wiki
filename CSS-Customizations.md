This is a list of some popular CSS customizations for Glowing Bear. You can use them by copying and pasting them into the "Custom CSS" box in the settings (on https://latest.glowing-bear.org only, for now)

## Change global font

If you want to use the excellent Lato font everywhere, add
```css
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
You might want to have the bufferlist always visible in the mobile layout. If so, you can use this:

```css
#sidebar[data-state=hidden] {
    transform: translate(0,0);
    -webkit-transform: translate(0,0);
}

.content[sidebar-state=hidden] #bufferlines, .content[sidebar-state=hidden] .footer {
    margin-left: 200px;
}
```