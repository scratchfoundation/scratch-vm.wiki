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
- We may want to use the [ICU message format](http://userguide.icu-project.org/formatparse/messages#TOC-MessageFormat) for a few reasons:
  1. The format used by Scratch 2.0 blocks doesn't support rearranging arguments as needed by target grammar.
  2. The ICU message format is very flexible and likely supports everything we need.
  3. Some parts of Scratch are starting to use `react-intl`, which uses the ICU message format.

## Annotated example

Note that although some parts of the value returned by `getInfo()` are not JSON-compatible, attempting to transfer the extension info through a JSON-only channel would still result in a usable description of the extension sufficient for project execution and filling in the block palette / toolbox.

```js
class SomeBlocks {
    constructor (runtimeProxy) {
        /**
         * A proxy to communicate with the Scratch 3.0 runtime across a worker boundary.
         * @type {Runtime}
         */
        this.runtime = runtimeProxy;
    }

    /**
     * @return {object} This extension's metadata.
     */
    getInfo () {
        return {
            // Required: the machine-readable name of this extension.
            // Will be used as the extension's namespace.
            id: 'someBlocks',

            // Optional: the human-readable name of this extension.
            // If not present, use the ID.
            name: 'Some Blocks',

            // Optional: URI for an icon for this extension. Data URI OK.
            // If not present, use a generic icon.
            // TODO: what file types are OK? All web images? Just PNG?
            iconURI: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAkAAAAFCAAAAACyOJm3AAAAFklEQVQYV2P4DwMMEMgAI/+DEUIMBgAEWB7i7uidhAAAAABJRU5ErkJggg==',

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

                    // Required: the human-readable text on this block, as a map from IETF
                    // language tags to strings in ICU message format. Note that
                    // '{MY_ARG,string}' tells the extension system the name and type of
                    // this argument. If the type is found in the `menus` object below,
                    // then this is a menu. If the extension only supplies one language,
                    // this may be a single string instead of a map.
                    // I make no claims about the correctness of my German grammar...
                    text: {
                        'en-US': 'give {MY_ARG,string} to my reporter',
                        'de-DE': 'Gib {MY_ARG,string} zu meinem Reporter'
                    }

                    // Optional: each argument may specify a default value.
                    // If absent, the default is a blank/empty field.
                    defaults: {
                        MY_ARG: 'some string'
                    }

                    // Required: the function implementing this block.
                    func: this.myReporter,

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

                        // Optional: the human-readable label for this item, in ICU format.
                        // Use `value` as the text if this is absent. 
                        text: 'Item One'
                    },

                    // The simplest form of a list item is a string which will be used as
                    // both value and text.
                    'itemId2'
                ],

                // Dynamic menu: returns an array as above.
                // Called each time the menu is opened.
                menuB: this.getItemsForMenuB
            },

            // Optional: list new target type(s) provided by this extension.
            targetTypes: [
                'wedo2', // automatically transformed to 'someBlocks.wedo2'
                'speech' // automatically transformed to 'someBlocks.speech'
            ]
        };
    }

    /**
     * Implement myReporter.
     * @param {object} args - the block's arguments.
     * @property {string} MY_ARG - the string value of the argument.
     * @returns {string} a string which includes the block argument value.
     */
    myReporter (args) {
        return `${args.MY_ARG} is my argument`;
    }
}
```
