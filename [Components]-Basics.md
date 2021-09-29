## simpleMarkdown

__simpleMarkdown(`string`, `params`)__ -  function that converts a string to a set of React components based on simple [__Markdown__](https://www.markdownguide.org/) constructs.

Available parameters (`params`) and their default values:

```js
    {
        links: null,
        br: false,
        externalLink: true,
        raw: false,
        json: false,
    }
```

- replaces `*text*` with `<em>text</em>`
- replaces `**text**` with `<strong>text</strong>`
- replaces \`text\` with `<span>text</span>`
- replaces `[text](link)` with `<a href="link">text</a>`
- when `externalLink` is __true__ then adds  "*components-external-link*" class to the `<a>` markup
- replaces newlines(`\n`) with `<p>` or with `<br/>` (if `br` key is __true__)
- when `json` is __true__ then `\\n` considered a newline
- also replaces `$link{index}` constructs with elements from the `links` array
- if `links` is string then it will be converted to `[links]`

if `raw` is __true__ then returns string with HTML markup without converting it to React components.

```js
// convert 'help' to simple markdown, replace '\n' with <br/>
simpleMarkdown(help, { br: true });

// convert 'info' to simple markdown,
// replace `$link1` with 'https://www.apple.com' and `$link2` with 'https://www.amazon.com'
let links = ['https://www.apple.com', 'https://www.amazon.com'];
simpleMarkdown(info, { links });

// convert 'message' (that was JSON string) to simple markdown, replace '\\n' with <br/>
simpleMarkdown(message, { br: true, json: true })
```


## Tables

> &#x2757; Description required
