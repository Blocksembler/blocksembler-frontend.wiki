# Developing a Custom Emulator Plugin

Blocksembler already provides a small selection of hardware implementation (e.g. the ANNA architecture). However, if the available plugins do not meet your needs, you can implement your own emulator plugin. This wiki page guides you through the required steps to run Blocksembler with your custom emulator plugin.

## Step 1: Create a new Plugin Folder

Blocksembler plugins are organized in the src/architectures directory. To add a new architecture, start by creating a dedicated subfolder named after the architecture you want to implement.

## Step 2: Define the Plugin

In order to define a plugin, you need to define following properties:

| Property Name      | Description                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| name               | String identifier of the architecture (used for folder and plugin naming).  |
| fileExtensions     | File extension used when exporting source code (e.g. `.asm`).               |
| parser             | Instance of an object that inheritats from `BaseParser` which is used to parse source code. |
| emulator           | Instance of an object that inheritats from `BaseEmulator` which is used to emulate assembly programs. |
| setupBlocklyBlocks | Function to define and register the custom Blockly blocks for this plugin.  |
| blocklyToolbox     | JSON definition of the Blockly toolbox layout and available categories as specified by the blockly library. |
| blocklyGenerator   | Code generator that converts Blockly blocks into assembly code.               |
| formatter          | Instance of an object that inheritats form `BaseFormatter` which is used to format (pretty-print) assembly code.  |

To define these properties, create a `plugin.ts` file in your plugin folder that exports a JSON object with all required fields. For reference, you can check the `plugin.ts in the `anna` architecture folder.

```js
import {AnnaEmulator} from "@/architectures/anna/emulator";
import {setupBlocklyBlocks} from "@/architectures/anna/blocks";
import {toolbox} from "@/architectures/anna/toolbox";
import {AnnaBlocklyGenerator} from "@/architectures/anna/generator";
import {AnnaAssemblyParser} from "@/architectures/anna/parser";
import {AnnaCodeFormatter} from "@/architectures/anna/formatter";
import {ArchitecturePlugin} from "@/types/plugin";

export default {
    name: "anna",
    fileExtension: "ac",
    parser: new AnnaAssemblyParser(),
    emulator: new AnnaEmulator(),
    setupBlockBlocks: setupBlocklyBlocks,
    blocklyToolbox: toolbox,
    blocklyGenerator: new AnnaBlocklyGenerator().generator,
    formatter: new AnnaCodeFormatter()
} satisfies ArchitecturePlugin;
```

## Step 3: Implement the Instruction Set

`TODO`

## Step 4: Implement the Emulator Class

`TODO`

## Step 5: Implement the Assembly Parser

`TODO`

## Step 6: Define the Blockrepresentations

`TODO`

## Step 7: Implement the Assembly Code Generator

`TODO`

## Step 8: Registrate the Plugin

`TODO`
