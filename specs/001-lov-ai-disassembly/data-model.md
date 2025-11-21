# Data Models

This document defines the structure of the key data entities in the "Legends of Valour AI-Assisted Disassembly" system.

## 1. Game Function

Represents a function within the disassembled executable.

- **`memory_address`**: `string` (e.g., "0x00401234") - The starting memory address of the function. This is the primary key.
- **`label`**: `string` (e.g., "inventory_add_item") - The human-readable name for the function, suggested by the AI and confirmed by a human.
- **`comments`**: `string` - AI-generated or human-written comments describing the function's purpose, parameters, and return values.
- **`cross_references`**: `array[string]` - A list of memory addresses of other functions that this function calls, or that call this function.

**State Transitions**:
- `discovered` -> `analyzed` -> `annotated` -> `verified`

## 2. Game Asset

Represents a piece of game content extracted from the executable. This is a generic container, and the specific structure is defined in the contracts.

- **`asset_id`**: `string` (e.g., "ITEM_SWORD_01", "DIALOG_KING_INTRO") - A unique identifier for the asset.
- **`asset_type`**: `string` (enum: `ITEM`, `DIALOG`, `MAP`, `SPRITE`) - The type of the game asset.
- **`source_address`**: `string` - The memory address or file offset where the asset data was extracted from.
- **`data`**: `object` - The structured data of the asset itself (e.g., JSON for dialog, YAML for items). See `contracts/` for specific schemas.

## 3. Annotation

Represents the output from the AI Analysis Layer. It's a suggestion that will be reviewed and committed.

- **`annotation_id`**: `uuid` - A unique identifier for the annotation suggestion.
- **`target_address`**: `string` - The memory address that this annotation applies to.
- **`suggested_label`**: `string` (optional) - The function or data label suggested by the AI.
- **`suggested_comment`**: `string` (optional) - The comment suggested by the AI.
- **`confidence_score`**: `float` - A score from 0.0 to 1.0 representing the AI's confidence in its suggestion.
- **`status`**: `string` (enum: `pending`, `accepted`, `rejected`) - The status of the suggestion.
