const fs = require('fs');
const zlib = require('zlib');
const nbt = require('prismarine-nbt');

const INPUT_FILE = 'yourname.litematic';
const OUTPUT_FILE = 'yournameX5.litematic';
const SCALE_XZ = 5;
const SCALE_Y = 5;
//optional SCALE_XZ and SCALE_Y
function unpackBlockStates(longArray, paletteSize, totalBlocks) {
    const bitsPerBlock = Math.max(2, Math.ceil(Math.log2(paletteSize)));
    const mask = (1n << BigInt(bitsPerBlock)) - 1n;
    const blocks = new Int32Array(totalBlocks);

    for (let i = 0; i < totalBlocks; i++) {
        const startBit = i * bitsPerBlock;
        const startLong = Math.floor(startBit / 64);
        const bitOffset = startBit % 64;

        let val = BigInt.asUintN(64, longArray[startLong]) >> BigInt(bitOffset);
        if (bitOffset + bitsPerBlock > 64 && startLong + 1 < longArray.length) {
            const nextLong = BigInt.asUintN(64, longArray[startLong + 1]);
            val |= nextLong << BigInt(64 - bitOffset);
        }
        blocks[i] = Number(val & mask);
    }
    return blocks;
}

function packBlockStates(blocks, paletteSize) {
    const bitsPerBlock = Math.max(2, Math.ceil(Math.log2(paletteSize)));
    const totalBits = blocks.length * bitsPerBlock;
    const numLongs = Math.ceil(totalBits / 64);
    const longArray = new BigInt64Array(numLongs);

    for (let i = 0; i < blocks.length; i++) {
        const val = BigInt(blocks[i]);
        const startBit = i * bitsPerBlock;
        const startLong = Math.floor(startBit / 64);
        const bitOffset = startBit % 64;

        longArray[startLong] |= val << BigInt(bitOffset);
        if (bitOffset + bitsPerBlock > 64) {
            longArray[startLong + 1] |= val >> BigInt(64 - bitOffset);
        }
    }
    return Array.from(longArray);
}

async function scaleLitematic() {
    const fileBuffer = fs.readFileSync(INPUT_FILE);
    const { parsed } = await nbt.parse(fileBuffer);
    const regions = parsed.value.Regions.value;

    let totalNewBlocks = 0;
    let totalNewVolume = 0;

    for (const regionName in regions) {
        const region = regions[regionName].value;
        const size = region.Size.value;
        const pos = region.Position.value;

        const oldW = Math.abs(size.x.value);
        const oldH = Math.abs(size.y.value);
        const oldL = Math.abs(size.z.value);
        const oldVolume = oldW * oldH * oldL;

        const palette = region.BlockStatePalette.value.value;
        const airIndex = palette.findIndex(b => b.Name.value === 'minecraft:air');

        const oldLongs = region.BlockStates.value.map(v =>
            typeof v === 'bigint' ? v : (BigInt(v[0]) << 32n) | BigInt(v[1] >>> 0)
        );
        const oldBlocks = unpackBlockStates(oldLongs, palette.length, oldVolume);

        const newW = oldW * SCALE_XZ;
        const newH = oldH * SCALE_Y;
        const newL = oldL * SCALE_XZ;
        const newVolume = newW * newH * newL;
        const newBlocks = new Int32Array(newVolume);

        for (let y = 0; y < oldH; y++) {
            for (let z = 0; z < oldL; z++) {
                for (let x = 0; x < oldW; x++) {
                    const blockId = oldBlocks[(y * oldL + z) * oldW + x];
                    if (blockId !== airIndex) totalNewBlocks += SCALE_XZ * SCALE_XZ * SCALE_Y;

                    for (let dz = 0; dz < SCALE_XZ; dz++) {
                        const nz = z * SCALE_XZ + dz;
                        const rowOffset = (y * newL + nz) * newW + x * SCALE_XZ;
                        newBlocks.fill(blockId, rowOffset, rowOffset + SCALE_XZ);
                    }
                }
            }
        }

        size.x.value *= SCALE_XZ;
        size.y.value *= SCALE_Y;
        size.z.value *= SCALE_XZ;
        pos.x.value *= SCALE_XZ;
        pos.y.value *= SCALE_Y;
        pos.z.value *= SCALE_XZ;

        const packedLongs = packBlockStates(newBlocks, palette.length);
        region.BlockStates.value = packedLongs;
        region.BlockStates.type = 'longArray';

        if (region.TileEntities) region.TileEntities.value.value = [];
        if (region.Entities) region.Entities.value.value = [];

        totalNewVolume += newVolume;
    }

    const meta = parsed.value.Metadata.value;
    meta.EnclosingSize.value.x.value *= SCALE_XZ;
    meta.EnclosingSize.value.y.value *= SCALE_Y;
    meta.EnclosingSize.value.z.value *= SCALE_XZ;
    meta.TotalBlocks.value = totalNewBlocks;
    meta.TotalVolume.value = totalNewVolume;

    const outUncompressed = nbt.writeUncompressed(parsed);
    const outGzipped = zlib.gzipSync(outUncompressed);
    fs.writeFileSync(OUTPUT_FILE, outGzipped);

    console.log(`Готово! Файл ${OUTPUT_FILE} создан (масштаб X/Z: x${SCALE_XZ}, Y: x${SCALE_Y}).`);
}

scaleLitematic().catch(console.error);
