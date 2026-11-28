# UI Interview Prep

Runnable, example-first prep for UI and front-end interviews: JavaScript, React, Angular and more, organised as study paths with expected output in every file.

<p align="center">
  <img src="assets/never-done.png" alt="Meme: 'Website is done!' 'False. A website is never done.'" width="420">
</p>

<p align="center"><em>Neither is interview prep. Tracks are added one at a time, so expect this repo to keep growing.</em></p>

## Tracks

| Track | Status | What it covers |
|---|---|---|
| [JavaScript](javascript/README.md) | Ready | The language from basics to internals: scope, closures, `this`, prototypes, the event loop, promises, immutability, patterns, built-ins, modules and output puzzles. 50 numbered lessons in 10 stages. |
| React | Coming soon | |
| Angular | Coming soon | |

Start with JavaScript. Most framework interview questions turn out to be JavaScript questions underneath.

## How each track works

- Every track is a folder with its own README that lists the lessons in study order.
- Every lesson file covers one concept. It starts with a `// Q:` and `// A:` summary, then numbered examples from simple to advanced.
- The expected output is written next to each line, so you can predict it, run the file and compare.

## How to run

You need [Node.js](https://nodejs.org) 22 or newer.

```
git clone https://github.com/tunirsaha/ui-interview-prep.git
cd ui-interview-prep/javascript
node 00-basics.js
```

Or skip running altogether: every example has its expected output in a comment next to it, so you can just read the files.

Browser-only files are marked in each track's README.

## Contributing

Found a wrong output comment or want to add an example? Open an issue or a pull request. Keep to the format: one concept per file, a `// Q:` and `// A:` header, numbered examples, and output comments that match a real run.

## License

[MIT](LICENSE)
