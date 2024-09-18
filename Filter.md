# Filter

## Overview

The `Filter` class is an **abstract** base class that represents a filter used for managing conditions. This class provides common functionality required to implement filters in an application, such as handling filter conditions, triggering events when filters are applied or reset, and managing filter metadata (e.g., column name and display label).

### Generic Parameters

The `Filter` class is generic and uses two type parameters:

- `T`: The data type of the value on which the filter operates (e.g., `string`, `number`, `Date`).
- `R`: The type of operations that the filter supports. This could be one of the following:
  - `ComparisonOperation`
  - `EqualOperation`
  - `LikeOperation`
  - `InOperation`

These operations represent different ways of filtering the data (e.g., comparison, equality, pattern matching, inclusion).

---

### Class Definition

```typescript
export abstract class Filter<T, R extends | ComparisonOperation | EqualOperation | LikeOperation | InOperation>
```

### Constructor

```typescript
constructor(column: string, label: string, conditions?: Condition<T, R>[])
```

#### Parameters:

- `column: string`: The name of the column or field that this filter will apply to.
- `label: string`: The label or display name for this filter (used for UI purposes).
- `conditions?: Condition<T, R>[]`: An optional array of initial filter conditions, specifying how the filter will operate on the data.

### Properties

#### `column: string`

**Description**: The name of the column or field to which this filter is applied.

**Access**: `public readonly`

#### `label: string`

**Description**: The label or display name of this filter. This is typically used in the user interface to describe the filter.

**Access**: `public readonly`

#### `_conditions: Condition<T, R>[]`

**Description**: A list of conditions associated with this filter. These conditions define the logic applied to filter the dataset.

**Access**: `protected`

#### `conditions: Condition<T, R>[]`

**Description**: Getter method that returns the list of filter conditions.

**Access**: `public`

**Returns**: An array of `Condition` instances representing the current filter conditions.

#### `_onReset: EventEmitter<void>`

**Description**: An event emitter that emits an event when the filter is reset.

**Access**: `private`

#### `onReset: EventEmitter<void>`

**Description**: Getter method that returns the `EventEmitter` triggered when the filter is reset.

**Access**: `public`

**Returns**: An `EventEmitter` that emits a `void` event when the filter is reset.

#### `_onApply: EventEmitter<void>`

**Description**: An event emitter that emits an event when the filter is applied.

**Access**: `private`

#### `onApply: EventEmitter<void>`

**Description**: Getter method that returns the `EventEmitter` triggered when the filter is applied.

**Access**: `public`

**Returns**: An `EventEmitter` that emits a `void` event when the filter is applied.

### Methods

#### `reset(): void`

**Description**: Clears all conditions from the filter and emits the `onReset` event to notify that the filter has been reset.

**Usage**: This method should be called when the filter is to be cleared (e.g., when the user clicks a "reset filter" button in the UI).

---

## Example Usage

Suppose you have a column `age` that you want to filter using comparison operations (`>`, `<`, `>=`, `<=`). You could create a subclass of the `Filter` class to implement this specific functionality ([see here](number-operation-filter)).

```typescript
class AgeFilter extends Filter<number, ComparisonOperation> {
  // Custom filter logic can go here
}
```

Once created, the `AgeFilter` could be instantiated as follows:

```typescript
const ageFilter = new AgeFilter("age", "Age Filter");
ageFilter.reset(); // Clears conditions and emits the reset event.
```

## Conclusion

The `Filter` class provides a flexible and reusable foundation for creating filters in an application. It manages filter metadata, handles filter conditions, and triggers important events when the filter state changes.
