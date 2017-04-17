
```js
// this is always included, for now
min: {
  middleware: ['data', 'text'],
  plugins: [
    'chalk',
    'filter',
    'verbose',
    'flags',
    'quick',
    'returnVals',
    'presets',
  ],
},

// fun deps
fun: {
  extends: ['min'],
  plugins: [
    'bar',
    'sparkly',
    'diff',
  ],
},

// quite common
formatting: [
  'formatter',
  'json',
  'time',
  'stringify',
  'highlight',
  'xterm',
  'clear',
],

// very helpful
debugging: {
  extends: ['min', 'formatting'],
  plugins: [
    'capture',
    'register',
    'sleep',
    'track',
    'timer',

    // saving
    'file',
  ],
},


// cli/ui
cli: {
  extends: ['min', 'debugging', 'formatting'],
  plugins: [
    'beep',
    'box',
    'notify',
    'progress',
    'table',
    'spinners',
  ],
},

// everything: default
latest: {
  extends: ['min', 'cli', 'debugging', 'formatting', 'fun'],
}
```


