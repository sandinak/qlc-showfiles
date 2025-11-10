# CampEvo Fixture Groups Summary

## File Statistics
- **Original file**: 11,040 lines (451K)
- **Updated file**: 43,084 lines (1.9M)
- **Total FixtureGroups**: 30 (IDs 0-29)

## Backups Created
- `CampEvo-0.1.qxw.backup-before-spacing` - Backup before adding spacing and new groups
- `CampEvo-0.1.qxw.backup-farts` - Backup before FARTS group fix
- `CampEvo-0.1.qxw.backup-20251110-093052` - Original backup before step fixtures

## Spacing Convention
All groups use consistent spacing between fixtures/groups:
- **FART horizontal spacing**: 3 pixels between each FART fixture column (in STAGE-ALL only)
- **Step horizontal spacing**: 4 pixels between each step column
- **Step vertical spacing**: 4 pixels between each step row (DS→CS, CS→US)
- **STAGE-ALL vertical gap**: 4 pixels between FART groups and step groups

## FixtureGroup Details

### 1. FART Groups (IDs 0-2)
Updated with 4-pixel horizontal spacing between each fixture.

#### **FART-SR** (ID 0)
- **Size**: 76 × 40
- **Fixtures**: 0-15 (16 fixtures)
- **Layout**: Vertical zigzag (each fixture's 40 heads go vertically)
- **Spacing**: 4 pixels between each fixture column
- **Calculation**: 16 fixtures + 15 gaps × 4 = 76 width

#### **FART-SL** (ID 1)
- **Size**: 76 × 40
- **Fixtures**: 16-31 (16 fixtures)
- **Layout**: Vertical zigzag (each fixture's 40 heads go vertically)
- **Spacing**: 4 pixels between each fixture column
- **Calculation**: 16 fixtures + 15 gaps × 4 = 76 width

#### **FARTS** (ID 2)
- **Size**: 156 × 40
- **Fixtures**: 0-31 (32 fixtures)
- **Layout**: FART-SR (left) + FART-SL (right) side by side with spacing
- **Spacing**: 4 pixels between each fixture column
- **Calculation**: 32 fixtures + 31 gaps × 4 = 156 width

### 2. Wall Groups (IDs 3-6)
Unchanged from original.

- **SRW-RGB** (ID 3): 45 × 3
- **SRW-W** (ID 4): 30 × 3
- **SLW-RGB** (ID 5): 45 × 3
- **SLW-W** (ID 6): 30 × 3

### 3. Individual Step Groups (IDs 7-18)
Each group is 64 × 8 (64 heads wide × 8 fixtures tall).

- **S-DS1** (ID 7): Fixtures 44-51
- **S-DS2** (ID 8): Fixtures 52-59
- **S-DS3** (ID 9): Fixtures 60-67
- **S-DS4** (ID 10): Fixtures 68-75
- **S-CS1** (ID 11): Fixtures 76-83
- **S-CS2** (ID 12): Fixtures 84-91
- **S-CS3** (ID 13): Fixtures 92-99
- **S-CS4** (ID 14): Fixtures 100-107
- **S-US1** (ID 15): Fixtures 108-115
- **S-US2** (ID 16): Fixtures 116-123
- **S-US3** (ID 17): Fixtures 124-131
- **S-US4** (ID 18): Fixtures 132-139

### 4. Step Row Groups (IDs 19-21)
Combine all steps in each horizontal row with 4-pixel vertical spacing between groups.

#### **S-DS-ALL** (ID 19)
- **Size**: 268 × 8
- **Groups**: DS1, DS2, DS3, DS4 (left to right)
- **Layout**: 4 groups of 64 wide + 3 gaps × 4
- **Calculation**: 4 × 64 + 3 × 4 = 268 width

#### **S-CS-ALL** (ID 20)
- **Size**: 268 × 8
- **Groups**: CS1, CS2, CS3, CS4 (left to right)
- **Layout**: Same as S-DS-ALL

#### **S-US-ALL** (ID 21)
- **Size**: 268 × 8
- **Groups**: US1, US2, US3, US4 (left to right)
- **Layout**: Same as S-DS-ALL

### 5. Step Column Groups (IDs 22-25)
Combine all steps in each vertical column (DS, CS, US stacked).

#### **S-1-ALL** (ID 22)
- **Size**: 64 × 32
- **Groups**: DS1, CS1, US1 (top to bottom)
- **Layout**: 64 wide, 3 × 8 + 2 gaps × 4 = 32 height
- **Spacing**: 4px vertical gap between DS1/CS1 and CS1/US1

#### **S-2-ALL** (ID 23)
- **Size**: 64 × 32
- **Groups**: DS2, CS2, US2 (top to bottom)
- **Spacing**: 4px vertical gap between rows

#### **S-3-ALL** (ID 24)
- **Size**: 64 × 32
- **Groups**: DS3, CS3, US3 (top to bottom)
- **Spacing**: 4px vertical gap between rows

#### **S-4-ALL** (ID 25)
- **Size**: 64 × 32
- **Groups**: DS4, CS4, US4 (top to bottom)
- **Spacing**: 4px vertical gap between rows

### 6. Two-Column Step Groups (IDs 26-27)
Combine two vertical columns side by side.

#### **S-12-ALL** (ID 26)
- **Size**: 132 × 32
- **Groups**: S-1-ALL + S-2-ALL (left to right)
- **Layout**: 2 × 64 + 1 gap × 4 = 132 width, 32 height
- **Spacing**: 4px horizontal gap between columns, 4px vertical gap between rows

#### **S-34-ALL** (ID 27)
- **Size**: 132 × 32
- **Groups**: S-3-ALL + S-4-ALL (left to right)
- **Spacing**: 4px horizontal gap between columns, 4px vertical gap between rows

### 7. Complete Step Matrix (ID 28)

#### **S-ALL** (ID 28)
- **Size**: 268 × 32
- **Groups**: All 12 step groups (DS1-4, CS1-4, US1-4)
- **Layout**:
  - Row 1 (Y=0-7): DS1, DS2, DS3, DS4
  - Gap (Y=8-11): 4px vertical spacing
  - Row 2 (Y=12-19): CS1, CS2, CS3, CS4
  - Gap (Y=20-23): 4px vertical spacing
  - Row 3 (Y=24-31): US1, US2, US3, US4
- **Spacing**: 4 pixels between each column, 4 pixels between each row
- **Calculation**: Width = 4 × 64 + 3 × 4 = 268, Height = 3 × 8 + 2 × 4 = 32

### 8. Complete Stage Layout (ID 29)

#### **STAGE-ALL** (ID 29)
- **Size**: 268 × 76
- **Components**:
  - **Top (Y=0-39)**: FART-SR and FART-SL with 3px spacing between fixtures
  - **Gap (Y=40-43)**: 4-pixel vertical separation
  - **Bottom (Y=44-75)**: S-ALL (all step groups)
- **Layout**:
  - FART-SR centered on US1 column (X=0-63)
  - FART-SL centered on US4 column (X=204-267)
  - FART fixtures have 3px horizontal spacing (16 fixtures + 15 gaps × 3 = 61 width)
  - All step groups maintain 4-pixel horizontal and vertical spacing
- **Calculation**: Width = 268 (same as S-ALL), Height = 40 + 4 + 32 = 76

## Layout Visualization

```
STAGE-ALL (268 × 76):
┌──────────────────────────────────────────────────────────────┐
│ FART-SR (centered on US1)    FART-SL (centered on US4)     │ Y=0-39
│ (3px spacing between fixtures)                              │
├──────────────────────────────────────────────────────────────┤
│                         4px gap                              │ Y=40-43
├──────────────────────────────────────────────────────────────┤
│ DS1  4px  DS2  4px  DS3  4px  DS4                           │ Y=44-51
│                         4px gap                              │ Y=52-55
│ CS1  4px  CS2  4px  CS3  4px  CS4                           │ Y=56-63
│                         4px gap                              │ Y=64-67
│ US1  4px  US2  4px  US3  4px  US4                           │ Y=68-75
└──────────────────────────────────────────────────────────────┘
```

## Verification Examples

### FART-SR Spacing
- Fixture 0 at X=0
- Fixture 1 at X=5 (4-pixel gap: X=1,2,3,4 empty)
- Fixture 2 at X=10 (4-pixel gap: X=6,7,8,9 empty)
- ...
- Fixture 15 at X=75

### S-DS-ALL Spacing
- DS1 ends at X=63 (fixture 51, head 63)
- 4-pixel gap (X=64,65,66,67 empty)
- DS2 starts at X=68 (fixture 52, head 0)

### S-1-ALL Layout
- DS1 at Y=0-7 (fixtures 44-51)
- 4-pixel gap (Y=8-11)
- CS1 at Y=12-19 (fixtures 76-83)
- 4-pixel gap (Y=20-23)
- US1 at Y=24-31 (fixtures 108-115)

## Usage Notes

1. **Individual Step Groups (7-18)**: Use for controlling single step sections
2. **Row Groups (19-21)**: Use for horizontal effects across all downstage, center, or upstage steps
3. **Column Groups (22-25)**: Use for vertical effects down a single column
4. **Two-Column Groups (26-27)**: Use for effects across two adjacent columns
5. **S-ALL (28)**: Use for effects across all step fixtures
6. **STAGE-ALL (29)**: Use for complete stage effects including FART and step fixtures

All spacing is implemented as empty positions in the fixture group matrix, creating visual gaps in the layout for better organization and control.

## Quick Reference Table

| ID | Name | Size | Description |
|----|------|------|-------------|
| 0 | FART-SR | 76×40 | Stage Right FART with 4px spacing |
| 1 | FART-SL | 76×40 | Stage Left FART with 4px spacing |
| 2 | FARTS | 156×40 | Combined FART-SR + FART-SL with 4px spacing |
| 3 | SRW-RGB | 45×3 | Stage Right Wall RGB |
| 4 | SRW-W | 30×3 | Stage Right Wall White |
| 5 | SLW-RGB | 45×3 | Stage Left Wall RGB |
| 6 | SLW-W | 30×3 | Stage Left Wall White |
| 7 | S-DS1 | 64×8 | Downstage Steps Column 1 |
| 8 | S-DS2 | 64×8 | Downstage Steps Column 2 |
| 9 | S-DS3 | 64×8 | Downstage Steps Column 3 |
| 10 | S-DS4 | 64×8 | Downstage Steps Column 4 |
| 11 | S-CS1 | 64×8 | Center Steps Column 1 |
| 12 | S-CS2 | 64×8 | Center Steps Column 2 |
| 13 | S-CS3 | 64×8 | Center Steps Column 3 |
| 14 | S-CS4 | 64×8 | Center Steps Column 4 |
| 15 | S-US1 | 64×8 | Upstage Steps Column 1 |
| 16 | S-US2 | 64×8 | Upstage Steps Column 2 |
| 17 | S-US3 | 64×8 | Upstage Steps Column 3 |
| 18 | S-US4 | 64×8 | Upstage Steps Column 4 |
| 19 | S-DS-ALL | 268×8 | All Downstage Steps (DS1-4) with 4px gaps |
| 20 | S-CS-ALL | 268×8 | All Center Steps (CS1-4) with 4px gaps |
| 21 | S-US-ALL | 268×8 | All Upstage Steps (US1-4) with 4px gaps |
| 22 | S-1-ALL | 64×32 | Column 1 Steps (DS1, CS1, US1) with 4px vertical gaps |
| 23 | S-2-ALL | 64×32 | Column 2 Steps (DS2, CS2, US2) with 4px vertical gaps |
| 24 | S-3-ALL | 64×32 | Column 3 Steps (DS3, CS3, US3) with 4px vertical gaps |
| 25 | S-4-ALL | 64×32 | Column 4 Steps (DS4, CS4, US4) with 4px vertical gaps |
| 26 | S-12-ALL | 132×32 | Columns 1-2 Steps with 4px gaps |
| 27 | S-34-ALL | 132×32 | Columns 3-4 Steps with 4px gaps |
| 28 | S-ALL | 268×32 | All Steps (DS1-4, CS1-4, US1-4) with 4px gaps |
| 29 | STAGE-ALL | 268×76 | Complete Stage (FART-SR, FART-SL, All Steps) |

## Testing Recommendations

1. **Test Individual Groups**: Start with individual step groups (7-18) to verify each section works correctly
2. **Test Row Groups**: Use S-DS-ALL, S-CS-ALL, S-US-ALL to test horizontal effects
3. **Test Column Groups**: Use S-1-ALL through S-4-ALL to test vertical effects
4. **Test Combined Groups**: Use S-12-ALL and S-34-ALL for two-column effects
5. **Test Complete Matrix**: Use S-ALL for full step matrix effects
6. **Test Complete Stage**: Use STAGE-ALL for complete stage effects including FART fixtures

## Known Issues / Notes

- The spacing is visual only - empty positions in the matrix do not correspond to physical fixtures
- When programming effects, account for the gaps in X/Y coordinates
- FART fixtures in STAGE-ALL use 3px spacing (not 4px) to fit better on the US columns
- Individual FART-SR and FART-SL groups (IDs 0-1) still use 4px spacing (76×40)
- FARTS group (ID 2) uses 4px spacing (156×40)
- Step column groups (S-1-ALL through S-4-ALL) now include 4px vertical gaps between rows
- All step combination groups maintain consistent 4px spacing both horizontally and vertically

