> 📝 👣  _someday, I would like to do a factoryChain that auto-echos based on an ast walk of what methods get called before they are called_


### fmtobj
![fmtobj](https://github.com/queckezz/fmt-obj/raw/master/intro.png)

[🔗 fmtobj][fmtobj] options, nice to use for


### prettyformat

- [🔗 prettyformat][prettyformat]

> not the prettiest colors, but good indentation & very fast

<img width="500" alt="screen shot 2017-06-14 at 3 09 14 am" src="https://user-images.githubusercontent.com/4022631/27127233-05c165fe-50af-11e7-9039-2aa3c8369445.png">

## pretty errors

<img width="929" alt="screen shot 2017-06-14 at 4 10 00 am" src="https://user-images.githubusercontent.com/4022631/27129493-696801be-50b7-11e7-986f-ea755d6ce2f7.png">


### [🔗 🆙 diff got an upgrade](https://github.com/fliphub/fliplog/blob/master/README.md#️-diff)
### [🔗 🆙 filtering also got improved](#-filtering)
### [🔗 🌲 tree](#-tree)
### [🔗 cleaner](#-cleaner)



### `.set('logger', console.log)`
> all output goes to this from `.echo`, defaults to console.log

example using [🔗 cleaner](#-cleaner) + `logger` to replace dirname anywhere in an infinitely deep log

```js
const dirMatch = new RegExp(__dirname, 'gmi')
const logger = (text, data) => {
  const clean = log
    .cleaner(true)
    .vals([dirMatch, x => typeof x === 'string'])
    .keys([dirMatch])
    .onMatch((arg, traverser) => arg.replace(dirMatch, 'funfunfun!'))
    .onNonMatch(arg => {
      // console.log({arg}, 'nonmatch')
    })
    .data({data, text})
    .clean()

  const cleaned = clean.cleaned()
  console.log(cleaned.text, cleaned.data)
}

log
  .preset('error')
  .data(new Error('prettyfull!'))
  .set('logger', logger)
  .echo()
```

### .sprintf 🚧 wip, (haven't added tests or even tried it yet)

uses [sprintf][sprintf]

<details><summary>jsdocs here until I finish it</summary>

  <code>
     * @desc @modifies this.templates
     * @param {string} id=null (when only 1 arg, this is the template and id is random)
     * @param {string} [template=null]
     * @return {FlipLog} @chainable
    addTemplate(id = null, template = null) {}
     * @see this.sprintf
     * @param {string} id dot.prop key of id on this.templates
     * @return {string} template for rendering
    getTemplate(id) {}
     * @see this.template
     * @see this.sprintf
     * @param {string} id dot.prop key of id on this.templates
     * @return {string} template for rendering
    useTemplate(id) {}
     * @desc pass in array to use the current template,
     *       or (id, array<string>) to render a specific template
     * @param {string} id dot.prop key of id on this.templates
     * @param {Array<string>} [args]
     * @return {FlipLog} @chainable
    sprintf(id, ...args) {}
  </code>

</details>


### .colorer

```js
.set('textFormatter')
```
```js
.set('colorer', color => text => fn(text, color))
```

> see .formatter, which is essentially `dataFormatter`
> this also allows custom coloring with custom colors

### `.strip()`
> strips colors from the text, uses .colorer & .textFormatter
### 🏭 factory
> creates a new scoped instance that contains very few leftover entries (mainly only if `.shush` is used)
### ↪ `.indent(number)`, `.prettyobj(obj)`
> auto-indents entire sets of data to allow easy indenting & deindenting

```js
log
  .indent(+1)
    .text('title')
    .echo()
    .indent(+1)                 // now at 2
      .prettyobj({purdy: true}) // <- also new object formatting
      .indent(-1)               // back to 1
    .dim('------')
    .echo()
    .indent(0)                  // can use 0 to go back to 0
  .text('zero')
  .echo()

```

### 🍰 `.preset('desc')`

> gets all hidden properties + symbols for `.data` & its prototype

#### `.getText()` `.getData()`
> same as .returnVals() but does not .reset
### 🐴 `.forceEcho()`
> ignores filtering, silencing, etc, this is used privately at the end stages after optimized checks pass, use with caution only when debugging

------- need to even just begin these docs ----
- [ ] [ansi][ansi]
- [ ] .colored (chalk)
- [ ] [prettysize][prettysize]
- [ ] catchAndThrow
- [ ] listr
- [ ] retro
- [ ] charm
- [ ] [sprintf][sprintf]
  - .addTemplate
  - .getTemplate
  - .useTemplate
  - .sprintf
------



----- todo ----
- [ ] improve spinners
- [ ] autoprogress into here out of cli pkg
- [ ] debug (for internal process - can have like .actionLog scoped array & disable it if envVar or pkgConfig - have a unified lib for this, use funwithflags)
- [ ] modular exports for usage as just pkgs and such minimal would make easier presets
- [ ] weights with actions (sms, email, file, api call, pkgjson config)
- [ ] .config('key', 'val') for cross-instance variable configuration

