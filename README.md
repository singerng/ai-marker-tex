# ai-marker-tex

Have you ever found it hard to keep track of which parts of your TeX files
you wrote yourself, and which your AI agents slopped on?
Fear no more!

## Usage

Add `ai-markers.tex` to your LaTeX repository and include it in your main file.

Add `\def\showaimarkers{1}` to your main TeX file to enable the markers (set to `0` to disable).

Now, inside your LaTeX document, you can use markers, either as environments:

```
\begin{AItext}
...
\end{AItext}
```

or inline as `\AI{...}`.

All marked text will show with a purple line on the left of the document,
and inline-marked text will also be purple.

You can also add the attached `AGENTS.md` file to your `~/.codex` directory,
or append it to your existing `AGENTS.md` file,
to have your Codex automatically use these macros whenever it's modifying your LaTeX.

## Credits

I was inspired to create these macros from similar formatting used in the
[Oct. 6, 2026 mathematics dump from Meta](https://research.meta.ai/blog/solving-open-research-problems-together).
