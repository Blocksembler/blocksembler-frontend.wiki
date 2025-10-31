# Developing a Custom Emulator Plugin

Blocksembler already provides a small selection of hardware implementations (e.g., the `ANNA` architecture). However, if the available plugins do not meet your requirements, you can create your own emulator plugin.

In this tutorial, we will implement a plugin for a custom 8-bit hardware architecture called `ARC`, which only supports the sequential execution of arithmetic instructions. For more advanced topics such as conditional jumps, please refer to the reference implementation of ANNA, which demonstrates the concepts needed to implement most modern architectures.

This wikipage is going to guid you through all the steps to implement a custom hardware architecture plugin. The required steps are:

1) [Creating a plugin folder](#step-1-creating-a-plugin-folder)
2) [Define a new Emulator](#step-2-define-a-new-emulator)
3) [Defining the `arc`-Instructions + `ArcInstructionFactory` scaffold](#step-3-defining-the-arc-instructions--arcinstructionfactory-scaffold)
4) [Extending the `ArcInstructionFactory`](#step-4---extending-the-arcinstructionfactory)
5) [Implementing the `add` instruction](#step-5---implementing-the-add-instruction)
6) [Defining a parser](#step-6-defining-a-parser)
7) [Defining the Blockly blocks](#step-7-defining-the-blockly-blocks)
8) [Defining the Blockly toolbox](#step-8-defining-the-blockly-toolbox)
9) [Defining the Blockly Code Generator](#step-9-defining-the-blockly-code-generator)
10) [Putting all Pieces together](#step-10-putting-all-pieces-together)

Hint: All commands in this tutorial assume that your present working directory is the root directory of your local `blocksembler-frontend` repository.

## Preliminary steps
Before getting started we need to clone and set up the `blocksembler-frontend`. The required steps can be found [here](https://github.com/Blocksembler/blocksembler-frontend?tab=readme-ov-file#run-from-source)

As this application is built using TypeScript, _Vue.js_ and _Blockly_ we recommend to get familiar with these technologies by reading the according tutorials provided by the respective projects.

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [vue.js Guide](https://vuejs.org/guide/introduction.html)
- [Blockly Getting Started](https://developers.google.com/blockly/guides/get-started/what-is-blockly)
- [Blockly Codelabs](https://blocklycodelabs.dev/)

## Step 1: Creating a plugin folder

Blocksembler plugins are stored in the `src/architectures` folder. By convention, each plugin folder is named after the corresponding architecture it implements, using lowercase letters. Therefore, we will add a new folder named `arc` to this directory.

```bash
mkdir src/architectures/arc
cd src/architectures/arc
```

## Step 2: Define a new Emulator

We are starting by defining a new Emulator, that is going to emulate your custom hardware, therefore this is also the place were we define all available registers, memory and word size. Every custom emulator needs to inherit from the `BaseEmulator` class.

> [!NOTE]  
> Depending on your development environment, you may encounter an error stating that `null` is not assignable to `InstructionFactory` 
> for the third argument of the super constructor call. This happens because every emulator requires a corresponding `InstructionFactory`
> implementation that defines how binary code is transformed into machine instruction objects. However, we will address this issue in
> the next step.


> [!NOTE]
> Blocksembler provides a custom API for working with binary numbers (words). In case you are not yet familiar with this API there is a 
> separate [wiki page](https://github.com/Blocksembler/blocksembler-frontend/wiki/The-Word-API) providing a introduction to it.

```typescript
/* src/architectures/arc/emulator.ts */

import {BaseEmulator, Word} from "@/architectures/emulator";

export const addressSize = 8;

class ArcEmulator extends BaseEmulator {
    constructor() {
        const registers = {
            'pc': Word.fromSignedIntValue(0, addressSize),
            'r0': Word.fromSignedIntValue(0, addressSize),
            'r1': Word.fromSignedIntValue(0, addressSize),
            'r2': Word.fromSignedIntValue(0, addressSize),
            'r3': Word.fromSignedIntValue(0, addressSize),
        }


        super(registers, addressSize, null, null);
    }
}
```

## Step 3: Defining the `arc`-Instructions + `ArcInstructionFactory` scaffold.

As mentioned in the previous step, our emulator requires an instruction factory that can translate both binary code and source code into instruction objects. Our new `ArcInstructionFactory` therefore needs to implement the `InstructionFactory` interface, which defines two methods: `createFromMnemonic` and `createFromOpCode`.

- **`createFromMnemonic(mnemonic: string): Instruction`**  
  Takes a mnemonic as its argument and returns the corresponding instruction object.  
  *Example:* Passing `add` will return an `AddInstruction` object.

- **`createFromOpCode(memory: Memory, address: number): Instruction`**  
  Takes two arguments: a reference to the emulator memory and the address within that memory.  
  Based on the binary layout of the instruction at that address, it returns the appropriate machine instruction object.


> [!NOTE]  
> For now, it is fine if the instruction factory always returns an `AddInstruction` object, since these methods are required to return a valid instruction.  
> In later steps, we will add the logic that distinguishes between the different available instructions.


```typescript
/* src/architectures/instructions.ts */

import {InstructionFactory, MemoryLocation} from "@/types/emulator";
import {BaseInstruction} from "@/architectures/instructions";
import {BaseEmulator} from "@/architectures/emulator";

class ArcInstructionFactory implements InstructionFactory {
    createFromMnemonic(mnemonic: string, args: Array<string>): BaseInstruction {
        return new AddInstruction()
    }

    createFromOpCode(memory: Array<MemoryLocation>, address: number): BaseInstruction {
        return new AddInstruction()
    }

}

class AddInstruction extends BaseInstruction {

}
```

After defining the instruction factory scaffold, we can update our emulator so that it instantiates a new instruction factory within its constructor.

```typescript
/* src/architectures/arc/emulator.ts */

// ...

class ArcEmulator extends BaseEmulator {
    constructor() {
        // ...
        super(registers, addressSize, new ArcInstructionFactory(), null);
    }
}
```

## Step 4 - Extending the `ArcInstructionFactory`

```typescript
/* src/architectures/arc/instructions.ts */

import {InstructionFactory, MemoryLocation} from "@/types/emulator";
import {BaseInstruction} from "@/architectures/instructions";
import {BaseEmulator} from "@/architectures/emulator";

export class ArcInstructionFactory implements InstructionFactory {
    createFromMnemonic(mnemonic: string, args: Array<string>): BaseInstruction {
        if (mnemonic === "add") {
            return new AddInstruction(args);
        }

        throw Error("Unknown mnemonic: " + mnemonic);
    }

    createFromOpCode(memory: Array<MemoryLocation>, address: number): BaseInstruction {
        const binaryCode = memory[address].value.toBitString();
        const opcode = binaryCode.slice(0, 4);

        if (opcode === "0000") {
            const argARegisterNumber = binaryCode.slice(4, 8);
            const argBRegisterNumber = binaryCode.slice(8, 12);

            return new AddInstruction([`r${parseInt(argARegisterNumber, 2)}`, `r${parseInt(argBRegisterNumber, 2)}`]);
        }

        throw Error("Unknown opcode: " + opcode);
    }

}

// ...

```


## Step 5 - Implementing the `add` instruction

For this tutorial, we assume the instruction layout `ooooaabb` , where  

- `o` denotes the **opcode**  
- `a` denotes the **first argument**  
- `b` denotes the **second argument**  
 
E.g. the binary code `00000110` can be translated in following components:

- opcode = `0000`
- first argument = `01` (-> 1)
- second argument = `11` (-> 3)

Assuming that `add` instructions are represented by the opcode `0000` this binary instrution can be interpreted as `add r1 r3`.

In each instruction class we need to override following three methods:

- **`toString()`**  
  Returns the assembly code representation of the instruction.  

- **`toMachineCode()`**  
  Returns the binary (machine) code of the instruction.  

- **`executeOn(emulator: Emulator)`**  
  Receives an emulator object as a parameter and manipulates the emulator state according to the instruction’s semantics.  
  *Important:* Instructions are **not** responsible for incrementing the `pc` register.  


> [!NOTE]
> Blocksembler provides a custom API for working with binary numbers (words). In case you are not yet familiar with this API there is a 
> separate [wiki page](https://github.com/Blocksembler/blocksembler-frontend/wiki/The-Word-API) providing a introduction to it.


```typescript
/* src/architectures/arc/instructions.ts */

import {InstructionFactory, MemoryLocation} from "@/types/emulator";
import {BaseInstruction} from "@/architectures/instructions";
import {BaseEmulator} from "@/architectures/emulator";

// ...

class AddInstruction extends BaseInstruction {

    get argA(): number {
        return this.args[0];
    }

    get argB(): number {
        return this.args[1];
    }

    toString(): string {
        return super.toString();
    }

    toMachineCode(): string {
        const opCode = "0000"

        const registerNumberArgA = parseInt(this.getA()[1]);
        const registerNumberArgB = parseInt(this.getB()[1]);

        return opCode + registerNumberArgA.toString(2).padStart(2, "0") + registerNumberArgB.toString(2).padStart(2, "0");
    }

    executeOn(e: BaseEmulator) {
        const regA = e.registers[`r${this.argA}`]
        const regB = e.registers[`r${this.argB}`]

        regA.set(regA.add(regB));
    }
}
```

## Step 6: Defining a parser

Since most assembly languages follow a similar syntax, *Blocksembler* already provides a customizable assembly code parser. To keep this tutorial short, we are going to use this default parser for our `arc` plugin.


> [!NOTE]  
> Checkout the `AnnaParser` to learn more about ways to customize the default behavior of the `BaseParser`.

## Step 7: Defining the Blockly Blocks.

```typescript
/* src/architectures/blocks.ts */

import * as Blockly from "blockly";

export const setupBlocklyBlocks = () => Blockly.common.defineBlocksWithJsonArray([
    {
        type: "add-instruction",
        message0: "add %1 and %2 and store result to first argument",
        args0: [
            {
                type: "field_number",
                name: "argA",
                value: 0,
                min: 0,
                max: 3,
            },
            {
                type: "field_number",
                name: "argB",
                value: 0,
                min: 0,
                max: 3,
            },        
        ],
        inputsInline: true,
        previousStatement: ["instruction", "label"],
        nextStatement: ["instruction"],
        colour: 230,
    },
];
```

## Step 8: Defining the Blockly toolbox.

```typescript
/* src/architectures/toolbox.ts */

export const toolbox = {
    kind: "flyoutToolbox",
    contents: [
        {
            kind: "block",
            type: "add-instruction",
        }
    ]
};
```

## Step 9: Defining the Blockly Code Generator.

```typescript
/* src/architectures/generator.ts */

import {BaseBlocklyGenerator, Order} from "@/architectures/generator";
import {Block, Generator} from "blockly";


export class ArcBlocklyGenerator extends BaseBlocklyGenerator {
    constructor() {
        super("arc");
    }

    setupGenerator(): void {
        super.setupGenerator();

        this.generator.forBlock["add-instruction"] = (block: Block): string => {
            const argA = block.getFieldValue("argA");
            const argB = block.getFieldValue("argB");

            return `add ${argA} ${argB}`;
        };
    }
}
``` 

## Step 10: Putting all Pieces together.

A plugin consists of the following components:  

- `name`  
- `fileExtension`  
- `parser`  
- `emulator`  
- `setupBlockBlocks`  
- `blocklyToolbox`  
- `blocklyGenerator`  
- `formatter`  

All of these components are combined into a single `ArchitecturePlugin` object, located at  
`src/architectures/arc/plugin.ts`.  

```typescript
/* src/architectures/plugin.ts */

import {ArcEmulator} from "@/architectures/arc/emulator";
import {setupBlocklyBlocks} from "@/architectures/arc/blocks";
import {toolbox} from "@/architectures/arc/toolbox";
import {ArcBlocklyGenerator} from "@/architectures/arc/generator";
import {BaseParser} from "@/architectures/parser";
import {BaseFormatter} from "@/architectures/formatter";
import {ArchitecturePlugin} from "@/types/plugin";

export default {
    name: "arc",
    fileExtension: "asm",
    parser: new BaseParser(),
    emulator: new ArcEmulator(),
    setupBlocklyBlocks: setupBlocklyBlocks,
    blocklyToolbox: toolbox,
    blocklyGenerator: new ArcBlocklyGenerator().generator,
    formatter: new BaseFormatter()
} satisfies ArchitecturePlugin;
```

Finally, we need to add the plugin to the pluginRegistry and set the name of the new plugin as the default plugin:

```typescript
/* src/architectures/pluginRegistry.ts */

import anna from "@/architectures/anna/plugin"
import armlet from "@/architectures/armlet/plugin"

// !! we need to import our new plugin
import arc from "@/architectures/arc/plugin"

import {ArchitecturePlugin} from "@/types/plugin";

// !! here we add our plugin to the already existing plugins.
let plugins: Array<ArchitecturePlugin> = [anna, armlet, arc];
export const pluginRegistry: Record<string, ArchitecturePlugin> = {};

for (const plugin of plugins) {
    pluginRegistry[plugin.name] = plugin;
}

```

Finally, we can set the default plugin to `arc`:

```typescript
import {reactive} from "vue";
import {BlocksemblerSettings} from "@/settings";
import {pluginRegistry} from "@/architectures/pluginRegistry";
import {setupDefaultBlocks} from "@/architectures/blocks";
import {logEvent} from "@/logging";
import {ArchitecturePlugin} from "@/types/plugin";
import {WorkspaceListener} from "@/types/state";
import {UUIDTypes, v4 as uuidv4} from "uuid";

declare global {
    interface Window {
        env: Record<string, string>;
    }
}

const architecturePluginKey = window.env["DEFAULT_ARCHITECTURE"] || 'arc'; // <<<--- This is were we can define the default plugin name

// ...
```

To test your implementation, start the development server with:

```bash
npm run dev
```