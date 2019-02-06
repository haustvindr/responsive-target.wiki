The _responsive target_ CSS snippet was created through some iterations of projects, always requiring this or that element to be shown in this or that screen size. It was pretty tiring to write specific rules in media queries to achieve this, so one day I decided to build a small code that could handle it at a global scope.

After a couple of iterations the code stabilized and was separated from the main CSS workload so it could be easily reused, even by basic copy-paste. Then, I had _the moment_ thinking along "why not" and set up this very repository. Who knows, someone might come and find this useful?

# How to set up

There is no fixed way to use this code, it is just pure CSS after all. Here are several easy possibilities:

1. **Download and include it in your templates with a _link_ tag**

Pretty straightforward: `<link rel='stylesheet' href='<path-to-the-file.css>'>`

2. **Download and include it in your CSS code with the _@import_ rule**

Very similar to the prior one: `@import '<path-to-the-file.css>';`

3. **Download and combine it in your CSS code with a CSS preprocessor**

This is often my use case, because I work with neatly separated CSS files and then combine them in its final form with LESS' _@import_.

The use case is the same as the previous one, except that you can use _@import_ everywhere to include the referenced file (as opposed to always-first standard _@import_ rule).

4. **Copy the source code and paste it in your CSS files**

After all, there are not that many lines of code.

**Don't forget to set up the `@viewport` rule in your code.**

# How to modify the code

It is not awkward to want to modify the code to make it fit better with your needs. It is not hard to do so, either.

There are only a couple of things that you may want to change:

## Modifying the breakpoints

Fairly direct. You just have to change the numbers in the media queries definitions. You need to properly change it in all the affected media queries, noticing the difference between the numbers used in `min-width` and `max-width` properties.

So, let's say you want to change the size 2 to 800-1024px instead of the default 900-1200px. You should proceed to change the original code:

```css
/* Rule constraining the size 3 */
@media all and (min-width: 1201px) and (max-width: 1500px)
{
    ...

/* Rule constraining the size 2 */
@media all and (min-width: 901px) and (max-width: 1200px)
{
    ...

/* Rule constraining the size 1 */
@media all and (min-width: 601px) and (max-width: 900px)
{
    ...
```

like this:

```css
/* Rule constraining the size 3 */
@media all and (min-width: 1025px) and (max-width: 1500px)
{
    ...

/* Rule constraining the size 2 */
@media all and (min-width: 801px) and (max-width: 1024px)
{
    ...

/* Rule constraining the size 1 */
@media all and (min-width: 601px) and (max-width: 800px)
{
    ...
```

Notice how the `min-width` properties should be configured with the desired breakpoint plus 1px, and the `max-width` properties used to "fence" the breakpoint are set up with the proper width. This is due to how the breakpoints are presented, preventing any overlap: 0px to 600px, 601px to 800px, 801px to 1024px, 1025px to 1200px, etc.

Also notice that we are changing not only the specific breakpoint (size 2) but also the previous and next size, so no gap is created between them. Every view size should be covered by one of the existing breakpoints.

The smallest and biggest breakpoints only have one configured width (`max-width` for the size 0 and `min-width` for size 5).

Pure CSS variables don't quite work for media queries definitions, which is a shame. I'm more of a "pure CSS" guy but if enough people ask for it (meaning this actually is read by someone!) I don't mind providing a SASS/LESS ready code with preprocessor variables to easily tune the breakpoints widths.

For more information about the internal works check the [how it's made wiki page](https://github.com/haustvindr/responsive-target/wiki/Implementation-specifics).

## Changing size names

I went with numerical sizes to decouple the breakpoints from the accostumed physical counterpart, mainly because that coupling was not true in many cases (1000px can be either a small tablet, or a big desktop with a windowed browser, or a 2-in-1 device, or...). Therefore I wanted something that could show a progression and try to live in a "content apt for fit" world.

Also, I am pretty fed up with websites showing me mobile controls in my desktop whenever I make the browser window slightly smaller, despite still having a lot of space, which ended in me configuring a "transitional" breakpoint.

Anyways. The naming scheme goes from size 0 to size 5. Changing the naming scheme is very easy, as you probably already guessed while I rambled on and on. You can even search and replace _size-*_ and be done with it.

Except, it wouldn't work. Check out the change from _size-0_ to _mobile_:

```css
[data-responsive-target~='not-size-0'],

[data-responsive-target|='from-size']:not([data-responsive-target~='from-size-0']),

[data-responsive-target~='to-size-0']
```

```css
[data-responsive-target~='not-mobile'],

[data-responsive-target|='from-size']:not([data-responsive-target~='from-mobile']),

[data-responsive-target~='to-mobile']
```

All seems fine? Check again. Specially the _from-size_ rule. Aha, you've got it now. The selectors do use advanced matching taking advantage of a standarized naming.

But, it still seems we can fix it, right?

```css
[data-responsive-target~='not-mobile'],

[data-responsive-target|='from']:not([data-responsive-target~='from-mobile']),

[data-responsive-target~='to-mobile']
```

Yes! Now all the _from-*_ will work fine, instead of _from-size-*_. But then...

```css
[data-responsive-target|='size']:not([data-responsive-target~='size-0'])

[data-responsive-target|='size']:not([data-responsive-target~='mobile'])
```

Oops.

**So, can't we rename breakpoints?**

**Yes, you still absolutely can**, but if you want to do it _easily_ you will need to use a prefix in the "normal" names, effectively substituting the prefix _size_ for your own. Like e.g. this:
1. in-mobile
2. in-tablet
3. in-window
4. in-desktop
5. in-widescreen
6. in-huge

Then, you can set the prefix in the code above and be done with the renaming:

```css
[data-responsive-target|='in']:not([data-responsive-target~='in-mobile']),
[data-responsive-target~='not-mobile'],

[data-responsive-target|='from']:not([data-responsive-target~='from-mobile']),

[data-responsive-target~='to-mobile']
```

This will effectively change the available target values to _in-*_, _not-*_, _from-*_ and _to-*_, where the **\*** is any name you want.

I know, it's somehow a little complicated. This is due to the CSS selector's use in the code, and there's no way around it unless you want to substitute the "one for all" existing rules. In the [implementation specifics](https://github.com/haustvindr/responsive-target/wiki/Implementation-specifics) page there should be enough information to do it, if you still want to do it without prefixes.

## Adding or deleting breakpoints

Now, this is a little more work than it seems, but doable. Check the [implementation specifics](https://github.com/haustvindr/responsive-target/wiki/Implementation-specifics) to get insights about how the code actually works. I'll try to explain to you an "easy guide" to accomplish this right here.

The code actually relies on having a fixed set of breakpoints. So, you just do it by threading carefully.

If you go through the breakpoints, you'll notice a pattern:
- there is one rule to **include** _size-*_ values
- there is one rule to **exclude** _not-size-*_ values
- there are **n rules** for lower sizes
- there are **n rules** for bigger sizes

Because of this, the steps to follow are these:
1. Add the new media query breakpoint before any of the others
2. Change the widths as necessary
3. Don't forget to change the last query to reflect the new width!
4. Copy the previously-first media query rules and paste them in your new one
5. Modify the sizes names in the rules for the 3 first ones
6. Add a new next size for the _to-size-*_ rules
7. Fix the sizes names in the last "max" rule
8. Proceed to add the new size to the _from-size-*_ rules in the rest of the breakpoints, except in the minimum one, where it's not needed, and in the last maximum one, where it's added to the _to-size-*_ rules instead

It might look like a lot, but it's easier than you think. Let's check it in code form.

1. First off, add the breakpoint
```css
/* We will "fix" the last breakpoint jumping 500px instead of 300px. */
@media all and (min-width: 1801px) and (max-width: 2100px)
{
}

/* This is the first of the list. Actually, it was. */
@media all and (min-width: 1501px) and (max-width: 2000px)
{
	[data-responsive-target|='size']:not([data-responsive-target~='size-4']),
	[data-responsive-target~='not-size-4'],
	
	[data-responsive-target~='from-size-5'],
	
	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1'],
	[data-responsive-target~='to-size-2'],
	[data-responsive-target~='to-size-3'],
	[data-responsive-target~='to-size-4']
	{
		display: none !important;
	}
}
```

2. Change the breakpoints widths
3. Don't forget the last "max" breakpoint!
```css
@media all and (min-width: 1801px) and (max-width: 2100px)
{
}

@media all and (min-width: 1501px) and (max-width: 1800px)
{
	[data-responsive-target|='size']:not([data-responsive-target~='size-4']),
	[data-responsive-target~='not-size-4'],
	
	[data-responsive-target~='from-size-5'],
	
	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1'],
	[data-responsive-target~='to-size-2'],
	[data-responsive-target~='to-size-3'],
	[data-responsive-target~='to-size-4']
	{
		display: none !important;
	}
}

...

/* Don't forget to change the "max" breakpoint width at the end if needed. */
@media all and (min-width: 2101px)
{
	...
}
```

4. Copy the last breakpoint rules
5. Modify the first rules to fix the size number
6. Add a new next size to the _to-size-*_ rules
```css
@media all and (min-width: 1801px) and (max-width: 2100px)
{
	/* from size-4 to size-5 */
	[data-responsive-target|='size']:not([data-responsive-target~='size-5']),
	[data-responsive-target~='not-size-5'],
	
	/* from size-5 to size-6 */
	[data-responsive-target~='from-size-6'],
	
	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1'],
	[data-responsive-target~='to-size-2'],
	[data-responsive-target~='to-size-3'],
	[data-responsive-target~='to-size-4'],
	/* added the size-4 to the list */
	[data-responsive-target~='to-size-5']
	{
		display: none !important;
	}
}
```

7. Fix the size names in the last "max" rule
```css
/* Last "max" rule. */
@media all and (min-width: 2001px)
{
	/* from size-5 to size-6 */
	[data-responsive-target|='size']:not([data-responsive-target~='size-6']),
	[data-responsive-target~='not-size-6'],

	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1'],
	[data-responsive-target~='to-size-2'],
	[data-responsive-target~='to-size-3'],
	[data-responsive-target~='to-size-4'],
	[data-responsive-target~='to-size-5']
	{
		display: none !important;
	}
}
```

8. Finally, add the next size to the _from-size-*_ rules list in the rest of the breakpoints where needed, and in the _to-size-*_ in the "max" breakpoint

```css
...

@media all and (min-width: 601px) and (max-width: 900px)
{
	/* won't change */
	[data-responsive-target|='size']:not([data-responsive-target~='size-1']),
	/* won't change */
	[data-responsive-target~='not-size-1'],
	
	[data-responsive-target~='from-size-2'],
	[data-responsive-target~='from-size-3'],
	[data-responsive-target~='from-size-4'],
	[data-responsive-target~='from-size-5'],
	/* added the new 7th size */
	[data-responsive-target~='from-size-6'],
	
	/* won't change */
	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1']
	{
		display: none !important;
	}
}

...

/* Last "max" rule. */
@media all and (min-width: 2001px)
{
	[data-responsive-target|='size']:not([data-responsive-target~='size-6']),
	[data-responsive-target~='not-size-6'],

	[data-responsive-target~='to-size-0'],
	[data-responsive-target~='to-size-1'],
	[data-responsive-target~='to-size-2'],
	[data-responsive-target~='to-size-3'],
	[data-responsive-target~='to-size-4'],
	[data-responsive-target~='to-size-5'],
	/* added the size-6 to the list */
	[data-responsive-target~='to-size-6']
	{
		display: none !important;
	}
}
```

It's not really complicated, but as seen requires a little fiddling by hand.