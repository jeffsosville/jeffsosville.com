# jeffsosville.com

Plain HTML. No build step. Vercel serves the files as they are.

- `index.html` is the home page.
- `style.css` holds all the styles.
- `cutters/` holds the novel. Each chapter is one file: `cutters/1.html` shows at jeffsosville.com/cutters/1.

To add a chapter: copy `cutters/_template.html` to `cutters/N.html`, paste in the text, remove the `noindex` line, and add a link to it in the chapter list on `index.html`.
