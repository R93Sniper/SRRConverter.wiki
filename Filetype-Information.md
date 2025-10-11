**File Format Overview – Legacy of Kain: Soul Reaver 1 & 2 Remastered**

This document outlines the file format used for the remastered assets in *Legacy of Kain: Soul Reaver 1* and *Soul Reaver 2*. While a complete specification has not yet been established, sufficient reverse‑engineering effort has enabled extraction of model data from the current asset files.  

At present, we have characterized:

| Asset type | Format name | Current status |
|------------|-------------|----------------|
| 3D models | **Soul Reaver Model (SRM)** | Mostly reverse engineered |
| Line/Lip-Sync data | **Soul Reaver Lines (SRL)** | Fully reverse engineered |
| Animation data | **Soul Reaver Animation (SRA)** | Not yet reverse‑engineered |

Both titles appear to share the same underlying file structures. Future research will focus on completing the SRA format definition and expanding support for additional asset types.

---

## The SRM File Format

The **SRM** (Soul Reaver Model) file is organized into four logical sections:

1. **Header** – contains model‑level metadata.  
2. **Material Data** – describes the textures that are applied to the model.  
3. **Bone Data** – stores skeletal information for animations.  
4. **Display Buffer** – holds the actual vertex, index and other geometry data.

Below we detail each section, focusing on what is currently known and how it can be used for extraction.

---

### 1. Header

| Offset | Size | Description |
|--------|------|-------------|
| 0x00   | 3 bytes | ASCII signature “SRM/x01” |
| 0x04   | 48 bytes | many fields are still unknown |

While many of the remaining 48 bytes appear to describe model data they are not required for extracting geometry. They will become important if custom models need to be authored.

---

### 2. Material Data

The material section immediately follows the header. It is a variable‑length block that lists all textures used by the model. Each texture has a *prefix* (the base name) and a *suffix* that indicates its role in the shader pipeline.

#### Texture Suffixes

| Suffix | Meaning |
|--------|---------|
| `_D`   | Diffuse map |
| `_N`   | Normal map |
| `_S`   | Specular map |
| `_E`   | Emissive map |

Because the game stores only the **prefix** in the SRM file, the suffix is reconstructed from a set of bit flags.

#### TextureType Flags

| Flag name  | Value (hex) | Description |
|------------|-------------|-------------|
| Diffuse    | `0x01`      | Diffuse texture present |
| Normal     | `0x02`      | Normal texture present |
| Specular   | `0x04`      | Specular texture present |
| Emissive   | `0x08`      | Emissive texture present |

These flags are stored as a single byte in each material entry.

#### Material Entry Structure

| Offset | Size | Type            | Field name       |
|--------|------|-----------------|------------------|
| 0x00   | 31 bytes | `char[31]` | TexturePrefix |
| 0x1F   | 1 byte    | `TextureType` | TextureFlags |

> **Note**: The prefix string is null‑terminated but padded to 31 bytes.

#### Material Palette

All these structures are brought together in the material palette. This is an array of materials the game indexes into when drawing a face. This is the full structure found directly after the header. It is fairly simple only containing a count of how many materials can be found, and the materials themselves.

| Offset | Type     | Field name |
|--------|------|----------|------------|
| 0x00   | `uint32` | TextureCount |
| 0x04   | `MaterialEntry[TextureCount]` | Materials |

---

### 2. Bone Data
*(This section applies **only** to SRM files that do **not** contain facial bones – i.e., where the “Facial Bone Count” field equals zero.)*
| Offset | Type        | Field name          |
|--------|-------------|---------------------|
| 0x00   | `uint32`    | Facial Bone Count   |
| 0x04   | `float[3] * 0x80` | Bone Positions (X, Y, Z) |
| 0x604  | `bool[0x80]` | Bone Active Flag     |

### Interpretation

1. **Facial Bone Count**  
   - Indicates how many facial bones are defined in the mesh.  
   - For ~95 % of SRM files this value is `0`.  
   - When the count is non‑zero, the structure described no longer applies; additional data follows that has not yet been reverse‑engineered.

2. **Bone Positions**  
   - A fixed array of 128 (`0x80`) 3‑component vectors (X, Y, Z).  
   - The coordinates are stored as little‑endian `float32` values in the order *X*, *Y*, *Z*.  
   - Only a subset of these bones is actually used by the model.

3. **Bone Active Flags**  
   - Immediately after the position data array comes 128 booleans (`0x80` bytes).  
   - Each flag corresponds to the bone at the same index in the position array: `true` = bone is referenced by the mesh; `false` = bone is unused.  
   - This design likely permits skeletal animation data to be shared across multiple meshes while keeping the actual vertex‑bone bindings lightweight.

---


> Rough draft. More to be done at another time.
