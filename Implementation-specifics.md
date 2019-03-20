Here I will try to explain how this snippet works, why, and some of the decisions I have made on the way.

### Custom attribute vs class

Earlier iterations of this code had classes as its rules. Of course this worked fine, but contributed greatly to readability problems in the elements' styles, and the target classes had to rely heavily on prefixes to avoid collisions. Changing the rules to use a `data-*` attribute selector solved these issues neatly and easily.

Compare the result yourself, first with the code based on classes (using a lean "resget-" as prefix):

```html
<div class='awesome-ad dark-bk full-width resget-size-2 resget-size-3'>
    ...
</div>
```

and then the more semantic current code:

```html
<div class='awesome-ad dark-bk full-width' data-responsive-target='size-2 size-3'>
    ...
</div>
```

Of course, being more semantic _requires_ more text to write, but I think that overall it's a fine tradeoff for the improved clarity.

### It's all about hiding things

The whole premise of this code is to selectively hide HTML elements based on the browser's viewport width. It is _really_ that simple.

By default, all elements are visible, which mean any element without the `data-responsive-target` attribute will perform as usual. The "hiding" is performed through the `display` property. When the selectors match, the `display` property is set to _none_.

```css
[data-responsive-target~='to-size-0'],
[data-responsive-target~='to-size-1']
{
	display: none !important;
}
```

The "!important" bit is... well, important. It provides a mechanism to override other `display` values you might have set. You don't want a hidden popup to show in a breakpoint it shouldn't, just because you "forgot" to account for your code overriding anything else.

Overall, this should work fine because, tipically, a good planned CSS code does not have many "!important", if any! Also, due to how the breakpoints are defined, the importance is only carried within the scope of the breakpoint where it is defined, losing the importance as soon as the active breakpoint changes.

### Breakpoints here and there

As I already said right above, breakpoints are defined not only with an upper/lower limit but with both. This allows for a perfectly fenced behavior, and to elegantly lose the "!important" when it's not needed.

```css
@media all and (min-width: 601px) and (max-width: 900px)
{
    ...
}
```

You should have noted that there is no pixel overlapping. If breakpoint #1 happens at 600px and #2 happens at 900px, then the queries are defined as <lower>-600px, 601-900px and 901-<higher>px.

The first breakpoint does not have a lower limit

```css
@media all and (max-width: 600px)
```

while the last one does not have an upper limit

```css
@media all and (min-width: 2001px)
```

Using this approach, is perfectly posible to add any number of intermediate breakpoints providing the limits on the existing ones are updated:

```css
@media all and (min-width: 601px) and (max-width: 2000px)
{
    ...
}
@media all and (max-width: 600px)
{
    ...
}
@media all and (min-width: 2001px)
{
    ...
}
```

```css
@media all and (min-width: 1201px) and (max-width: 2000px)
{
    ...
}
@media all and (min-width: 601px) and (max-width: 1200px)
{
    ...
}
@media all and (min-width: 301px) and (max-width: 600px)
{
    ...
}
@media all and (max-width: 300px)
{
    ...
}
@media all and (min-width: 2001px)
{
    ...
}
```

The chosen widths come from my experience developing web UIs, and checking some statistics over the Internet. Those were too many to include here, but I specially like the presentation done in https://medium.freecodecamp.org/the-100-correct-way-to-do-css-breakpoints-88d6a5ba1862 though I don't really concur with his naming proposals as I favor a more abstract approach.

Having a very big screen at work (+27 inches), I felt the need to include one last breakpoint for very big screens. There is too much empty space if you ever maximize a website in these screens, which is also true for "ultrawide" screens. My ideal workflow for websites supporting those sizes would be switching to a "adaptable" or "fluid" strategies when reaching that breakpoint, however you should do what is better for your project, the snippet merely provides an extra width to play with.

### It's all about the selectors

The grunt work is, obviously, the selectors in the rules.

There are 4 types of features for hiding stuff: `size-n`, `not-size-n`, `from-size-n` and `to-size-n`. Each of them has presence in every breakpoint (with a couple of exceptions), but their implementation greatly differ.

#### Explicitly excluding: the `not-size-n` feature

Fairly easy, most probably I don't even have to explain it: _for each breakpoint just exclude the elements matching the specific size_.

This is done by including a very simple rule in each breakpoint:

```css
/* Size 1 */
@media all and (min-width: 601px) and (max-width: 900px)
{
    [data-responsive-target~='not-size-1']
    {
        display: none !important;
    }
}
/* Size 0 */
@media all and (max-width: 600px)
{
    [data-responsive-target~='not-size-0']
    {
        display: none !important;
    }
}

...

/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target~='not-size-X']
    {
        display: none !important;
    }
}
```

The selector used is, of course, an attribute selector. Please note the _"any of the values in the list"_ selector (the `~=`) instead of the _"the value is exactly"_ one (`=`), this is what allows combination of several values in the attribute.

```html
<div data-responsive-target='not-size-0 not-size-1 not-size-3'>
```

Were it to be the `=` selector matching, the CSS part would need to look like

```css
[data-responsive-target='not-size-0 not-size-1 not-size-3']
```

... which is obviously a pain.

#### Implicitly excluding: the `size-n` feature

This works in a similar way as the `not-size-n` feature, but the difference is somewhat big: _it must hide the element in any size except the requested one_. That is, instead of hiding an element in one size, it actually hides the element in _all the other sizes_.

However, there is a case use of combinability desireness: _I want to show this element in this size and in this other, but not in the rest_. Thankfully, there can be only one active breakpoint at any time, because (as you might remember) I am "fencing" the breakpoint in both lower and upper limits! Therefore, the code needs to check only the current active breakpoint:

```css
/* Size 1 */
@media all and (min-width: 601px) and (max-width: 900px)
{
    [data-responsive-target|='size']:not([data-responsive-target~='size-1'])
    {
        display: none !important;
    }
}
/* Size 0 */
@media all and (max-width: 600px)
{
    [data-responsive-target|='size']:not([data-responsive-target~='size-0'])
    {
        display: none !important;
    }
}

...

/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target|='size']:not([data-responsive-target~='size-X'])
    {
        display: none !important;
    }
}
```

The concept is easy: fetch any `size-n` except the one that matches the current breakpoint. This will, of course, effectively hide all the `size-n` targetted elements out of the current breakpoint size.

Note the _any value of the list that starts with_ selector (`|=`). This makes the code much smaller, not needing to bring a list of any other sizes to build the rule.

#### Hiding elements from any size to the maximum: the `to-size-n` feature

Pretty much as the description says: _this feature will hide elements from the requested size (included) up to the maximum_. This feature is particularly useful for hiding e.g. desktop-only elements in mobile.

You might think that the feature can use the same approach as the `size-n` feature with the `|=` selector:

```css
/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target|='to-size']:not([data-responsive-target~='to-size-X'])
    {
        display: none !important;
    }
}
```

but, then we should exclude from the rule any _higher_ size as well, don't we?

```css
/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target|='to-size']:not([data-responsive-target~='to-size-X']),
    [data-responsive-target|='to-size']:not([data-responsive-target~='to-size-<X+1>']),
    [data-responsive-target|='to-size']:not([data-responsive-target~='to-size-<X+2>'])
    {
        display: none !important;
    }
}
```

Well, this wouldn't really work.

The reason is that the rules will fight between them: the first one will include <X+1> and <X+2>, and the second one will include <X> and <X+2>, and so on. Therefore, there's no way around it: it needs a line for every size included.

```css
/* Size 1 */
@media all and (min-width: 601px) and (max-width: 900px)
{
    [data-responsive-target~='to-size-0'],
    [data-responsive-target~='to-size-1']
    {
        display: none !important;
    }
}
/* Size 0 */
@media all and (max-width: 600px)
{
    [data-responsive-target~='to-size-0']
    {
        display: none !important;
    }
}

...

/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target~='to-size-0'],
    [data-responsive-target~='to-size-1'],
    ...
    [data-responsive-target~='to-size-X']
    {
        display: none !important;
    }
}
```

The maximum breakpoint will simply take advantage of the `|=` selector:

```css
/* Size 5 */
@media all and (min-width: 2001px)
{
    [data-responsive-target|='to-size'
    {
        display: none !important;
    }
}
```

#### Hiding elements from lower sizes: the `from-size-n` feature

Much like `to-size-n`, this feature works by _hiding the elements with a lower size than the requested one_. Again, the implementation is very similar to the `to-size-n`. In this case the list of rules need to take account of the sizes higher than the current breakpoint.

```css
/* Size 1 */
@media all and (min-width: 601px) and (max-width: 900px)
{
    [data-responsive-target~='from-size-2'],
    [data-responsive-target~='from-size-3'],
    [data-responsive-target~='from-size-4'],
    [data-responsive-target~='from-size-5']
    {
        display: none !important;
    }
}
/* Size 0 */
@media all and (max-width: 600px)
{
    [data-responsive-target|='from-size']:not([data-responsive-target~='from-size-0'])
    {
        display: none !important;
    }
}

...

/* Size X */
@media all and (min-width: AAApx) and (max-width: BBBpx)
{
    [data-responsive-target~='from-size-<X+1>'],
    [data-responsive-target~='from-size-<X+2>'],
    ...
    [data-responsive-target~='to-size-<max>']
    {
        display: none !important;
    }
}
```

The minimum rule does not need a list, because it needs to exclude only one size (size 0), therefore a combination of the `|=` and `:not` selectors works fine.

The maximum rule does not need any rule, because conceptually the assertion "show this element in sizes bigger than the maximum one" makes little sense!