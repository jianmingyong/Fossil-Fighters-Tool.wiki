# MAR Archive

This archive format is rather simple and do not contain headers about original file names and such. The game uses indexes to identify files in each MAR archive.

```text
File Header
    0x00h 4     ID "MAR" (0x0052414D)
    0x04h 4     Number of MCM files
    0x08h N*8   MCM File Lists (see below)
    ....  ....  MCM File Data

MCM File Lists
    0x00h 4     MCM file offset (Offset from MAR+0)
    0x04h 4     Game Data file size (decompressed)
```

# MCM File

This file contains information about the original data file size and the type of compression used. After doing this step, you would get the actual raw binary data to be read in-game.

The original data are split into 8kb chunks which is then compressed via the compression types below. If you noticed, there are two compression types. Data can be compressed twice per chunk.

```text
File Header
    0x00h 4     ID "MCM" (0x004D434D)
    0x04h 4     Decompressed data size
    0x08h 4     Max size per chunk in bytes (Usually 8kb)
    0x0Ch 4     Number of chunks
    0x10h 1     Compression Type 1 (0x00: None, 0x01: RLE, 0x02: LZSS, 0x03: Huffman)
    0x11h 1     Compression Type 2 (0x00: None, 0x01: RLE, 0x02: LZSS, 0x03: Huffman)
    0x12h 2     Padding
    0x14h N*4   Data Chunk offsets (Offset from MCM+0)
    ....  4     End of file (EOF) offset (Offset from MCM+0)
    ....  ....  MCM Data
```