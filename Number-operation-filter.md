# Number operation filter

## Overview

The `NumberOperationFilter` class is a concrete implementation of the `AbstractOperationFilter` class. It is designed to handle number-based filtering operations, such as comparison or equality operations. This class allows filtering numeric data by applying either a comparison or an equality operation.

### Class: `NumberOperationFilter`

This class extends the generic `AbstractOperationFilter` class and specializes in number-based filtering.

### Constructor

```typescript
constructor(column: string, label: string, conditions?: Condition[])
```

#### Parameters:

- `column: string`: The name of the column or field that the filter applies to.
- `label: string`: The label or display name for the filter.
- `conditions?: Condition[]`: An optional array of conditions to initialize the filter with.

#### Remarks:

Only one condition is allowed for operation filters. If more than one condition is provided, a `RangeError` will be thrown by the parent class constructor.

### Properties

#### `_conditions` (protected)

```typescript
protected _conditions: Condition[] = [];
```

- **Type:** `Condition[]`
- **Description:** The internal array of conditions for the filter. This filter allows only a single condition.

#### `onApply` (public)

```typescript
onApply: EventEmitter;
```

- **Type:** `EventEmitter`
- **Description:** Emits an event when the filter is applied.

### Methods

#### `apply` (public, override)

```typescript
apply(value: number, operation: ComparisonOperation | EqualOperation): void;
```

- **Type:** `void`
- **Description:** Applies a number-based condition to the filter. This method sets a new condition using the provided number value and operation and overwrites any existing conditions. It also emits an event signaling that the filter has been applied.
- **Parameters:**
  - `value: number`: The numeric value to compare or check for equality.
  - `operation: ComparisonOperation | EqualOperation`: The operation to be applied, either a comparison or equality operation.

#### Remarks:

The `apply` method updates the filter's conditions with the given numeric value and operation, and then emits the `onApply` event to indicate that the filter has been applied.

## Usage

The `NumberOperationFilter` class is useful for filtering number-based fields in a dataset. It provides functionality to filter by both comparison (e.g., greater than, less than) and equality (exact match).

### Example Usage

Suppose you want to filter a dataset based on an age column where the age is greater than 30:

```typescript
const ageFilter = new NumberOperationFilter("age", "Age Filter");
ageFilter.apply(30, ComparisonOperation.GreaterThan); // Filters for ages greater than 30
```
