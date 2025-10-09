# Developing a Custom Emulator Plugin

Blocksembler already provides a small selection of hardware implementations (e.g., the `ANNA` architecture). However, if the available plugins do not meet your requirements, you can create your own emulator plugin.

In this tutorial, we will implement a plugin for a custom 8-bit hardware architecture called `ARC`, which only supports the sequential execution of arithmetic instructions. For more advanced topics such as conditional jumps, please refer to the reference implementation of ANNA, which demonstrates the concepts needed to implement most modern architectures.

Hint: All commands in this tutorial assume that your present working directory is the root directory of your local `blocksembler-frontend` repository.

## Step 1: Creating a plugin folder

Blocksembler plugins are stored in the `src/architectures` folder. By convention, each plugin folder is named after the corresponding architecture it implements, using lowercase letters. Therefore, we will add a new folder named `arc` to this directory.

```bash
mkdir src/architectures/arc
cd src/architectures/arc
```

## Step 2: Define a new Emulator

We are starting by defining a new Emulator, that is going to emulate your custom hardware, therefore this is also the place were we define all available registers, memory and word size. Every custom emulator needs to inherit from the `BaseEmulator` class.


> [!CAUTION]  
> Depending on your development environment, you may encounter an error stating that `null` is not assignable to `InstructionFactory` 
> for the third argument of the super constructor call. This happens because every emulator requires a corresponding `InstructionFactory`
> implementation that defines how binary code is transformed into machine instruction objects. However, we will address this issue in
> the next step.

```typescript
import {BaseEmulator, Word} from "@/architectures/emulator";

export const addressSize = 8;

class ArcEmulator extends BaseEmulator {
    constructor() {
        const registers = {
            'pc': Word.fromSignedIntValue(0, addressSize),
            'acc': Word.fromSignedIntValue(0, addressSize),
        }


        super(registers, addressSize, null, null);
    }
}
```