> If you can speak Chinese, please refer to [reveal-pug-talk @ Tsunaou/zhihu](https://zhuanlan.zhihu.com/p/403004001).


***
After `npm run build`:

- Add the following to `index.pug`:

  `script(src="node_modules/reveal.js/plugin/highlight/highlight.js")`

  `link(rel="stylesheet", href="node_modules/reveal.js/plugin/highlight/monokai.css")`
***
- `index.pug`:
  - Modify `plugins: [RevealChalkboard]` to `plugins: [RevealChalkboard, RevealHighlight]`
***