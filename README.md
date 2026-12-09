# Read-Only VSFS Inspector

A command-line file system inspector written in C11 for the Very Simple File System (VSFS). The program analyzes a 64 KB disk image, traverses nested directories, expands direct and single-indirect block pointers, and detects file system metadata inconsistencies without modifying the original image.

## Project Background

Completed for CSC 139: Operating System Principles at California State University, Sacramento, Fall 2026.

The purpose of this project is to understand how file systems organize raw disk blocks into files and directories and how inconsistencies can occur when an update is interrupted.

## Implementation and Attribution

### My Implementation

I completed the five inspection functions in the provided `statimg.c` starter file:

- `validate_superblock()` - Validates the magic number and file system geometry.
- `check_block_ptr()` - Checks block pointer boundaries, allocation status, and duplicate ownership.
- `print_inode_blocks()` - Displays direct and single-indirect block pointers.
- `walk_dir()` - Recursively traverses directories, counts inode references, and detects invalid directory entries and cycles.
- `check_all_inodes_and_blocks()` - Cross-checks inode metadata, allocation bitmaps, block ownership, and link counts.

I also added a file-size check to reject truncated or unreadable disk images.

### Provided Starter Code

The following materials were provided by Dr. Daryl Posnett:

- `vsfs.h` - File system constants and structure definitions.
- `Makefile` - Compilation and testing commands.
- `test_imgs/` - Eight pre-built disk images.
- The original `statimg.c` scaffold, including the file system context, helper functions, and main program orchestration.

Course materials are published with the instructor's explicit permission.

## Architecture

The inspector operates in three phases:

1. **Load and Validate:** Open the disk image in binary read-only mode, validate the superblock, and load the allocation bitmaps and inode table.
2. **Directory Traversal:** Recursively walk directories from the root inode, record actual inode references, and detect dangling directory entries and directory cycles.
3. **Consistency Checks:** Examine allocated inodes and their block pointers, compare recorded and actual link counts, and identify leaked or incorrectly allocated blocks.

Directory traversal and block ownership checks are performed separately so that hard-linked files do not produce false duplicate-block errors.

## Detected Inconsistencies

| Diagnostic | Description |
| --- | --- |
| `bad_superblock` | Invalid magic number or file system geometry |
| `inode_bitmap_mismatch` | Inode allocation bitmap disagrees with inode type |
| `invalid_block_ptr` | Block pointer falls outside the valid data region |
| `unmarked_block` | Referenced block is not marked as allocated |
| `duplicate_block` | Multiple pointers reference the same data block |
| `leaked_block` | Allocated block has no inode references |
| `dangling_dirent` | Directory entry references an invalid or free inode |
| `link_count_mismatch` | Stored link count differs from actual references |
| `orphan_inode` | Allocated inode has no directory references |
| `dir_cycle` | Directory traversal encounters an already visited directory |

## Requirements

- x86-64 Linux
- GCC with C11 support
- Make
- Valgrind (for memory testing)

## Build and Run

Clone the repository:

```bash
git clone https://github.com/npanah/vsfs-inspector.git
cd vsfs-inspector
```

Compile the program:

```bash
make
```

Inspect a clean disk image:

```bash
./statimg test_imgs/clean.img
```

Inspect a corrupted disk image:

```bash
./statimg test_imgs/cycle.img
```

Run the provided test target:

```bash
make test
```

Run memory verification:

```bash
make test-valgrind
```

Remove the compiled executable:

```bash
make clean
```

## Example Output

### Clean Disk Image

```text
SUPERBLOCK blocks=64 inodes=64 data_start=7 data_blocks=57
ENTRY path=/a.txt inode=1 type=FILE size=120 links=2 blocks=[8]
ENTRY path=/docs inode=2 type=DIR size=128 links=2 blocks=[9]
ENTRY path=/docs/a_link.txt inode=1 type=FILE size=120 links=2 blocks=[8]
ENTRY path=/docs/big.bin inode=3 type=FILE size=10240 links=1 blocks=[10,11,12,13,14,15,16,17,18,19,20] indirect=18
STATUS clean
```

### Invalid Superblock

```text
ERROR bad_superblock magic=0xdeadbeef
STATUS corrupt errors=1
```

### Exit Status

| Code | Meaning |
| --- | --- |
| 0 | Clean file system |
| 1 | File system corruption detected |
| 2 | Invalid arguments, unreadable image, or input error |

## Verification and Test Results

The submitted implementation received 100/100 and passed all 13 instructor tests on December 8, 2026.

| Test | Result |
| --- | --- |
| submission_check | PASS |
| compile | PASS |
| clean_image | PASS |
| bad_magic | PASS |
| leak_block | PASS |
| unmarked_block | PASS |
| dup_block | PASS |
| dir_links | PASS |
| orphan_inode | PASS |
| dir_cycle | PASS |
| invalid_args | PASS |
| missing_file | PASS |
| valgrind | PASS |

**Total: 13/13 tests passed.**

## Limitations and Future Improvements

The inspector is designed for the fixed 64-block VSFS format used in the course. It detects inconsistencies but does not repair corrupted images.

Future improvements could include supporting variable-sized disk images, traversing directory entries stored in indirect blocks, and adding more test images containing multiple simultaneous inconsistencies.

## Author

Nazanin Panah

Computer Science, California State University, Sacramento

[GitHub](https://github.com/npanah)