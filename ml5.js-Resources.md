## ml5.js 1.0 Resources

- [ml5.js website](https://ml5js.org)
- [ml5.js glossary](https://docs.ml5js.org/#/learn/ml5-glossary)
- [ml5.js official examples](https://editor.p5js.org/ml5/sketches)
- In order to use ml5.js 1.0, include this `<script>` tag in the index.html file:

```javascript
<script src="https://unpkg.com/ml5@1/dist/ml5.min.js"></script>
```

## ml5.js prior to 1.0 Release

- When would I need to use an old version of ml5.js?
  - If you would like to use a particular model, such as FeatureExtractor or StyleTransfer, which is currently only supported in older versions of ml5.js.
  - If you encounter a code example or tutorial that uses an old version of ml5.js.
  - More specifically, some sketches written for older versions of ml5.js may use `ml5@latest` in the `<script>` tag. This tag automatically loads the latest version of ml5.js, which worked fine before ml5.js 1.0 was released, but [now causes errors](https://docs.ml5js.org/#/welcome/faq?id=what-happened-to-older-ml5js-releases) because these sketches are not compatible with ml5.js 1.0.
- In these instances, update the `<script>` tag in the index.html file of your project to the following (or specify the exact version you need):

```javascript
<script src="https://unpkg.com/ml5@0.12.2/dist/ml5.min.js"></script>
```

- In addition, you can find archived sites for the 0.12.2 version of ml5.js below:
  - [Archived ml5.js website](https://archive.ml5js.org/)
  - [Archived ml5.js documentation](https://archive-docs.ml5js.org/)
