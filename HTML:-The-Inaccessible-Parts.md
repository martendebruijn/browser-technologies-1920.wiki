# [HTML: The Inaccessible Parts](https://daverupert.com/2020/02/html-the-inaccessible-parts/)

Door gebruik te maken van de juiste HTML elementen i.p.v. `div` of `span` kunnen we de toegankelijkheid enorm verbeteren.
Hierna volgt er een lijst van HTML elementen die tekort komen.

- Number Inputs aren't inclusive

```html
<input type="number" />
```

- Date inputs not ready for use

```html
<input type="date" />
```

- Search Inputs aren't as useful as originally thought

```html
<input type="search" />
```

- Select Multiple has a 25.3% success rate

```html
<select multiple></select>
```

- Numerous errors with the progress element

```html
<progress></progress>
```

- Numerous errors with the rare meter element

```html
<meter></meter>
```

- Dialog not ready for production

```html
<dialog></dialog>
```

- Details/Summary are only good in limited contexts (e.g. Details doesn't work as an accordion)

```html
<details><summary></summary></details>
```

- The native HTML video Player is a very inconsistent experience for screen readers

```html
<video></video>
```

- Technically this is JavaScript, but the screen reader JAWS announces Clickable when the element or one its ancestors have a click event handler.

```html
<div onclick></div>
```

- aria-label, aria-labelledby en aria descibedby only work on certain elements... and not div elements

```html
<div aria-label></div>
```

- Block links in a Card UI have usability issues

```html
<a href><div>Block Links</div></a>
```

- Aria-controls doesn't do anything

```html
aria-controls
```

- The best way to make accessible tabs is to remove role="tablist", role="tab", role="tabpanel" from their tabs.

```html
role="tablist"
```
