# Scratch 2.0 extensions

For reference, here's what a minimal Scratch 2.0 extension looks like. See https://github.com/LLK/scratchx/wiki#the-extension-descriptor for more details.

NOTE: This code doesn't follow Scratch 2.0 conventions -- it's as bare-bones as I could make it, just to show the functionality involved. Please don't use this as a reference when creating a Scratch 2.0 extension.

```js
var extension = {
    _shutdown: function () {
        // extension shutdown code here
    },
    
    _getStatus: function () {
        return {status: 2, msg: 'Ready'};
    },
    
    myReporter: function (myStringArg) {
        return myStringArg + ' is my argument';
    }
};

var descriptor = {
    blocks: [
        ['r', 'give %s to my reporter', 'myReporter', 'default string']
    ]
};

ScratchExtensions.register('My barebones extension', descriptor, extension);
```

# Current Scratch 3.0 blocks package

As of 8 May 2017, this is what we currently have in Scratch 3.0:

In `scratch-vm/src/blocks/scratch3_someBlocks.js`:
```js
class SomeBlocks {
    constructor (runtime) {
        /**
         * The Scratch 3.0 runtime.
         * @type {Runtime}
         */
        this.runtime = runtime;
    }

    /**
     * Retrieve the block primitives implemented by this package.
     * @return {object.<string, Function>} Mapping of opcode to Function.
     */
    getPrimitives () {
        return {
            someBlocks_myReporter: this.myReporter
        };
    }

    /**
     * Implement myReporter.
     * @param {object} args - the block's arguments.
     * @property {string} MY_ARG - the string value of the argument.
     */
    myReporter (args) {
        return args.MY_ARG + ' is my argument';
    }
}
```

The blocks also must be registered in `scratch-blocks/blocks_vertical/*.js`. These files include content like this:

```xml
<category name="Some Category" colour="#D65CD6" secondaryColour="#BD42BD">
  <block type="someBlocks_myReporter">
    <value name="MY_ARG">
      <shadow type="text">
        <field name="TEXT">world</field>
      </shadow>
    </value>
  </block>
```

```js
Blockly.Blocks.someBlocks_myReporter = {
    init: function () {
        this.jsonInit({
            message0: "give %1 to my reporter",
            args0: [{type: "input_value", name: "MY_ARG"}],
            inputsInline: !0,
            output: "String",
            category: Blockly.Categories.someCategory,
            colour: Blockly.Colours.someCategory.primary,
            colourSecondary: Blockly.Colours.someCategory.secondary,
            colourTertiary: Blockly.Colours.someCategory.tertiary,
            outputShape: Blockly.OUTPUT_SHAPE_ROUND
        })
    }
};
```

# Proposal

We can extend the current Scratch 3.0 implementation with metadata similar to the extension descriptor from Scratch 2.0 extensions, resulting in a self-contained block package.

Goals to keep in mind:
- It should be possible to run the blocks in a worker.
- It should be possible to translate the blocks' text.
- We may want to use the [ICU message format](https://formatjs.io/guides/message-syntax/) for a few reasons:
  1. The format used by Scratch 2.0 blocks doesn't support rearranging arguments as needed by target grammar.
  2. The ICU message format is very flexible and likely supports everything we need.
  3. Some parts of Scratch are starting to use `react-intl`, which uses the ICU message format.

## Annotated example

Note that although some parts of the value returned by `getInfo()` are not JSON-compatible, attempting to transfer the extension info through a JSON-only channel would still result in a usable description of the extension sufficient for project execution and filling in the block palette / toolbox.

Note that this example is written as an ES5 "class" to represent how a user extension might be written for better browser compatibility. For internal "extensions" -- ones written by us, which will go through our build process -- can be written as ES6 classes if we prefer.

```js
var SomeBlocks = function (runtimeProxy) {
    /**
     * A proxy to communicate with the Scratch 3.0 runtime across a worker boundary.
     * @type {Runtime}
     */
    this.runtime = runtimeProxy;
};

/**
 * @return {object} This extension's metadata.
 */
SomeBlocks.prototype.getInfo = function () {
    return {
        // Required: the machine-readable name of this extension.
        // Will be used as the extension's namespace.
        id: 'someBlocks',

        // Optional: the human-readable name of this extension as string.
        // This and any other string to be displayed in the Scratch UI may either be
        // a string or a call to `intlDefineMessage`; a plain string will not be
        // translated whereas a call to `intlDefineMessage` will connect the string
        // to the translation map (see below). The `intlDefineMessage` call is
        // similar to `defineMessages` from `react-intl` in form, but will actually
        // call some extension support code to do its magic. For example, we will
        // internally namespace the messages such that two extensions could have
        // messages with the same ID without colliding.
        // See also: https://github.com/yahoo/react-intl/wiki/API#definemessages
        name: intlDefineMessage({
            id: 'extensionName',
            defaultMessage: 'Some Blocks',
            translationHint: 'Extension name'
        }),

        // Optional: URI for a block icon, to display at the edge of each block for this extension. 
        // Data URI OK.
        // TODO: what file types are OK? All web images? Just PNG?
        blockIconURI: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAkAAAAFCAAAAACyOJm3AAAAFklEQVQYV2P4DwMMEMgAI/+DEUIMBgAEWB7i7uidhAAAAABJRU5ErkJggg==',

        // Optional: URI for an icon to be displayed in the blocks category menu.
        // If not present, the menu will display the block icon, if one is present.
        // Otherwise, the category menu shows its default filled circle.
        // Data URI OK.
        // TODO: what file types are OK? All web images? Just PNG?
        menuIconURI: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAkAAAAFCAAAAACyOJm3AAAAFklEQVQYV2P4DwMMEMgAI/+DEUIMBgAEWB7i7uidhAAAAABJRU5ErkJggg==',

        // Optional: Link to documentation content for this extension.
        // If not present, offer no link.
        docsURI: 'https://....',

        // Required: the list of blocks implemented by this extension,
        // in the order intended for display.
        blocks: [
            {
                // Required: the machine-readable name of this operation.
                // This will appear in project JSON.
                opcode: 'myReporter', // becomes 'someBlocks.myReporter'

                // Required: the kind of block we're defining, from a predefined list:
                // 'command' - a normal command block, like "move {} steps"
                // 'reporter' - returns a value, like "direction"
                // 'Boolean' - same as 'reporter' but returns a Boolean value
                // 'hat' - starts a stack if its value is truthy
                // 'conditional' - control flow, like "if {}" or "repeat {}"
                // A 'conditional' block may return the one-based index of a branch
                // to run, or it may return zero/falsy to run no branch. Each time a
                // child branch finishes, the block is called again. This is only a
                // slight change to the current model for control flow blocks, and is
                // also compatible with returning true/false for an "if" or "repeat"
                // block.
                // TODO: Consider Blockly-like nextStatement, previousStatement, and
                // output attributes as an alternative. Those are more flexible, but
                // allow bad combinations.
                blockType: 'reporter',

                // Required for conditional blocks, ignored for others: the number of
                // child branches this block controls. An "if" or "repeat" block would
                // specify a branch count of 1; an "if-else" block would specify a
                // branch count of 2.
                // TODO: should we support dynamic branch count for "switch"-likes?
                branchCount: 0,

                // Optional, default false: whether or not this block ends a stack.
                // The "forever" and "stop all" blocks would specify true here.
                terminal: true,

                // Optional, default false: whether or not to block all threads while
                // this block is busy. This is for things like the "touching color"
                // block in compatibility mode, and is only needed if the VM runs in a
                // worker. We might even consider omitting it from extension docs...
                blockAllThreads: false,

                // Required: the human-readable text on this block, including argument
                // placeholders. Argument placeholders should be in [MACRO_CASE] and
                // must be [ENCLOSED_WITHIN_SQUARE_BRACKETS].
                text: intlDefineMessage({
                    id: 'myReporter',
                    defaultMessage: 'letter [LETTER_NUM] of [TEXT]',
                    translationHint: 'Label on the "myReporter" block'
                }),

                // Required: describe each argument.
                // Note that this is an array: the order of arguments will be used
                arguments: {
                    // Required: the ID of the argument, which will be the name in the
                    // args object passed to the implementation function.
                    LETTER_NUM: {
                        // Required: type of the argument / shape of the block input
                        type: 'number',

                        // Optional: the default value of the argument
                        default: 1
                    },

                    // Required: the ID of the argument, which will be the name in the
                    // args object passed to the implementation function.
                    TEXT: {
                        // Required: type of the argument / shape of the block input
                        type: 'string',

                            // Optional: the default value of the argument
                        default: intlDefineMessage({
                            id: 'myReporter.TEXT_default',
                            defaultMessage: 'text',
                            translationHint: 'Default for "TEXT" argument of "myReporter"'
                        })
                    }
                },

                // Required: the function implementing this block.
                func: 'myReporter',

                // Optional: list of target types for which this block should appear.
                // If absent, assume it applies to all builtin targets -- that is:
                // ['sprite', 'stage']
                filter: ['someBlocks.wedo2', 'sprite', 'stage']
            },
            {
                // Another block...
            }
        ],

        // Optional: define extension-specific menus here.
        menus: {
            // Required: an identifier for this menu, unique within this extension.
            menuA: [
                // Static menu: list items which should appear in the menu.
                {
                    // Required: the value of the menu item when it is chosen.
                    value: 'itemId1',

                    // Optional: the human-readable label for this item.
                    // Use `value` as the text if this is absent.
                    text: intlDefineMessage({
                        id: 'menuA_item1',
                        defaultMessage: 'Item One',
                        translationHint: 'Label for item 1 of menu A'
                    })
                },

                // The simplest form of a list item is a string which will be used as
                // both value and text.
                'itemId2'
            ],

            // Dynamic menu: returns an array as above.
            // Called each time the menu is opened.
            menuB: 'getItemsForMenuB'
        },

        // Optional: translations
        translation_map: {
            de: {
                'extensionName': 'Einige Blöcke',
                'myReporter': 'Buchstabe [LETTER_NUM] von [TEXT]',
                'myReporter.TEXT_default': 'Text',
                'menuA_item1': 'Artikel eins',

                // Dynamic menus can be translated too
                'menuB_example': 'Beispiel',

                // This message contains ICU placeholders (see `myReporter()` below)
                'myReporter.result': 'Buchstabe {LETTER_NUM} von {TEXT} ist {LETTER}.'
            },
            it: {
                // ...
            }
        },

        // Optional: list new target type(s) provided by this extension.
        targetTypes: [
            'wedo2', // automatically transformed to 'someBlocks.wedo2'
            'speech' // automatically transformed to 'someBlocks.speech'
        ]
    };
};

/**
 * Implement myReporter.
 * @param {object} args - the block's arguments.
 * @property {string} MY_ARG - the string value of the argument.
 * @returns {string} a string which includes the block argument value.
 */
SomeBlocks.prototype.myReporter = function (args) {
    // This message contains ICU placeholders, not Scratch placeholders
    const message = intlDefineMessage({
        id: 'myReporter.result',
        defaultMessage: 'Letter {LETTER_NUM} of {TEXT} is {LETTER}.',
        description: 'The text template for the "myReporter" block result'
    });

    // Note: this implementation is not Unicode-clean; it's just here as an example.
    const result = args.TEXT.charAt(args.LETTER_NUM);

    return message.format({
        LETTER_NUM: args.LETTER_NUM,
        TEXT: args.TEXT,
        LETTER: result
    });
};
```

# Extension initialization

Each extension in Scratch 3.0 is sandboxed in its own [web worker](https://html.spec.whatwg.org/multipage/workers.html) along with a small amount of support code. Below is a rough depiction of the sequence of events between the request to load an extension and that extension being ready to run blocks. For the sake of this example, assume `ext1.js` is an extension file.

| Main thread | | Extension worker |
| - | - | - |
| User requests to load an extension | | |
| GUI asks extension manager to load `ext1.js` | | |
| Extension manager puts `ext1.js` into the extension-load queue | | |
| Extension manager starts a new worker | -> | |
| | | Extension worker loads support code |
| Central dispatch handshakes with new extension worker | -> | |
| | | Worker dispatch system returns handshake |
| | <- | Extension worker asks to be allocated an extension |
| Extension manager allocates the next ID (say, `0`) and the next extension in the queue (`ext1.js`) to the extension worker as one composite action | -> | |
| | | Extension worker loads `ext1.js` |
| | <- | Extension worker registers service `extension0` with dispatch system |

TBD: when the VM attempts to call the implementation of a block provided by this instance of `ext1.js` we need to make sure that turns into a call to a method on the `extension0` service. I don't think that'll be too difficult but the details aren't yet clear.