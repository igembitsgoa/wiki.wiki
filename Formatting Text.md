Here's a sample block of text from the wiki.

```pug
block article
    +heading("Problem")
    p.
        This is a paragraph.
    h2 This is a level 2 heading.
    p.
        This is another paragraph.
    h3 This is a level 3 heading.
    p.
        This is a third paragraph.
```

## Headings
Top level headings that correspond to the table of contents on the left work as follows:
```pug
+heading("Heading Text)
```
Please keep in mind the plus sign. Doesn't work without it. 

Second, third and fourth level headings require regular HTML tags:
```
h2 This is a second level heading.
h3 Third level heading.
h4 Fourth level headings.
```

It is recommended that you avoid `h4` and beyond, because that gets to levels of nesting that are too deep. If at that point, consider breaking up the main heading into two parts, or other forms of organising the content.

## Regular Paragraphs
```pug
p This is a single line paragraph.
p.
    This is a multi line paragraph.
    This has multiple lines.
    But they show up as part of the same paragraph.
```
is rendered as  

>This is a single line paragraph.
>
>This is a multi line paragraph. This has multiple lines. But they show up as part of the same paragraph.


Please keep in mind the dot and the indentation.

## Bold Text
```pug
p.
    This is regular text.
    #[strong This is bold text.]
```
is rendered as 

> This is regular text. **This is bold text.**

## Italicized Text
```pug
p.
    This is regular text.
    #[em This is italicized text.]
```
is rendered as
> This is regular text. *This is italicized text.*

## Underlined Text
```pug
p.
    This is regular text.
    #[u This is underlined text.]
```
is rendered as 
> This is regular text. <ins>This is underlined text.</ins>

## Combining Formatting
```pug
p.
    This is regular text.
    #[em #strong[This text is bold and italicized.]]
    #[em #u[This text is underlined and italicized.]]
```
is rendered as 
> This is regular text. ***This text is bold and italicized.*** <ins>*This text is underlined and italicized.*</ins>

---
Up next: [Links](https://github.com/igembitsgoa/wiki/wiki/Links)