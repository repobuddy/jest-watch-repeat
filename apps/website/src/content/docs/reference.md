---
title: Options and keys
description: The configuration options, the keys in the prompts, and the plugin class jest-watch-repeat exports.
---

## Options

Pass options as the second item of a `watchPlugins` entry:

```json
{
  "jest": {
    "watchPlugins": [
      ["jest-watch-repeat", { "key": "x", "prompt": "loop the tests", "always-repeat": true }]
    ]
  }
}
```

| Option | Default | Meaning |
| --- | --- | --- |
| `key` | `'r'` | The key that opens the prompt. It is case sensitive. |
| `prompt` | `'repeat test runs'` | The text in Jest's usage list, shown as `Press r to <prompt>.` |
| `always-repeat` | `false` | Keep repeating after a failed run. |

Jest adds the full stop, so leave it out of `prompt`. An option set to `null` or `undefined` uses the default.

### Choosing a key

- `u`, `i` and `q` are reserved by Jest. Jest refuses to start with a `Watch plugin configuration error`.
- `p` or `t` replaces Jest's own filter on that key, which then disappears from the usage list.
- Avoid `a`, `c`, `f`, `o` and `w`. Jest handles these itself, outside its plugin list.

## Keys in the prompts

| Prompt | Key | Effect |
| --- | --- | --- |
| Number | `0` to `9` | Adds a digit. |
| Number | `Backspace` | Removes the last digit. |
| Number | `Enter` | Continues with a positive count. An empty or invalid count cancels. |
| Number | `Esc` | Leaves repeat mode. |
| Run only failed tests? | `y` or `Y` | Yes. |
| Run only failed tests? | `n`, `N` or `Enter` | No. |
| Run only failed tests? | `Esc` | Leaves repeat mode. |

Other keys are ignored.

## The plugin class

The package has one export, the default export `RepeatPlugin`. Jest creates it and calls its methods, so
you only need this section to understand or test the plugin. The examples drive it the way Jest does.

### Constructor

```text
new RepeatPlugin({ config, stdout })
  config: { key?: string; prompt?: string; 'always-repeat'?: boolean }
  stdout: the stream the prompts are written to
```

Returns a plugin with the given options filled in over the defaults.

```ts
import RepeatPlugin from 'jest-watch-repeat'

const plugin = new RepeatPlugin({ config: { 'always-repeat': true }, stdout: process.stdout })

console.log(plugin.config) // => { key: 'r', prompt: 'repeat test runs', 'always-repeat': true }
```

### getUsageInfo

```text
getUsageInfo(): { key: string; prompt: string }
```

Returns what Jest lists under `Watch Usage`.

```ts
import RepeatPlugin from 'jest-watch-repeat'

console.log(new RepeatPlugin({ config: {}, stdout: process.stdout }).getUsageInfo()) // => { key: 'r', prompt: 'repeat test runs' }
console.log(new RepeatPlugin({ config: { key: 'x' }, stdout: process.stdout }).getUsageInfo()) // => { key: 'x', prompt: 'repeat test runs' }
```

### apply, run and onKey

```text
apply(jestHooks): void
run(globalConfig, updateConfigAndRun): Promise<void>
onKey(key: string): void
```

`apply` subscribes to the end of each test run. `run` shows the prompts when you press the plugin's key.
`onKey` receives each key you type while the prompts are open.

`run` resolves once both prompts are answered, after asking Jest for the first test run.
It rejects when you press `Esc` or submit an invalid count. Each finished run then asks for the next one.

```ts
import RepeatPlugin from 'jest-watch-repeat'

const plugin = new RepeatPlugin({ config: {}, stdout: { write() {} } })

let testRunComplete = (_results: { success: boolean }) => {}
plugin.apply({ onTestRunComplete: (listener: typeof testRunComplete) => (testRunComplete = listener) })

const requests: object[] = []
const answered = plugin.run({}, (options: object) => requests.push(options))

plugin.onKey('3')
plugin.onKey('\r') // Enter
await new Promise((resolve) => setImmediate(resolve)) // the second prompt opens
plugin.onKey('n')
await answered

console.log(requests.length) // => 1

testRunComplete({ success: true })
testRunComplete({ success: true })
testRunComplete({ success: true })

console.log(requests) // => [ {}, { onlyFailures: false }, { onlyFailures: false } ]
```
