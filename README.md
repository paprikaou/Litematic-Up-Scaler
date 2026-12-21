# Litematic Upscaler

A simple Node.js script that upscales Minecraft `.litematic` schematics along the X, Z, and Y axes. Great for map art, pixel art, and large floor patterns.

You can set any scale factors (`SCALE_XZ` and `SCALE_Y`) at the top of the script.

## How to use

1. Clone the repository and open the folder:
```bash
git clone https://github.com
cd repo-name
```

2. Install the required package:
```bash
npm install prismarine-nbt
```

3. Put your `.litematic` file in the **root folder** of the project.
4. Open the script and **change `INPUT_FILE` and `OUTPUT_FILE` to match your file names** (and adjust the scale if needed).
5. Run the script — the upscaled file will be saved in the **same root folder**:
```bash
node index.js
```

> **Note:** Best used for full blocks, as stairs, slabs, and entities are duplicated as-is or cleared.
