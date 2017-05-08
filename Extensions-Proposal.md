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

We should do something cool.