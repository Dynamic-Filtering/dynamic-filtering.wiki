# Date range filter

## Overview

The `DateRangeFilter` class extends the `AbstractRangeFilter` to handle filtering based on date ranges. It allows specifying one or two conditions for date comparison operations, such as greater than and less than. This is particularly useful for filtering datasets by date ranges, such as finding records within a specific time period.

### Class: `DateRangeFilter`

This class specializes in filtering date ranges, extending the generic `AbstractRangeFilter` to apply filtering logic for date values.

### Constructor

```typescript
constructor(column: string, label: string, conditions?: Condition[])
```

#### Parameters:

- `column: string`: The name of the column or field that the filter applies to.
- `label: string`: The label or display name of the filter.
- `conditions?: Condition[]`: An optional array of conditions to initialize the filter with. The array may contain one or two conditions, representing the range limits.

#### Remarks:

- The filter can only accept one or two conditions at a time. If more than two conditions are provided, the parent class will throw a `RangeError`.
- This filter is specifically designed to handle date comparison operations, making it ideal for filtering by date ranges, such as selecting records within a start and end date.

### Properties

#### `_conditions` (protected)

```typescript
protected _conditions: Condition[] = [];
```

- **Type:** `Condition[]`
- **Description:** The internal array of conditions representing the filter's range boundaries.

#### `onApply` (public)

```typescript
onApply: EventEmitter;
```

- **Type:** `EventEmitter`
- **Description:** Emits an event when the filter is applied or updated with new conditions.

### Methods

#### `apply` (public)

```typescript
apply(value1: Date, operation1: ComparisonOperation, value2: Date, operation2: ComparisonOperation): void;
```

- **Type:** `void`
- **Description:** Applies two date conditions to the filter to define a range. The method creates conditions using the provided dates and their respective comparison operations and updates the filter with them.
- **Parameters:**
  - `value1: Date`: The first date value representing one boundary of the range (either start or end).
  - `operation1: ComparisonOperation`: The comparison operation for `value1` (e.g., greater than, less than).
  - `value2: Date`: The second date value representing the other boundary of the range.
  - `operation2: ComparisonOperation`: The comparison operation for `value2`.

#### Remarks:

The `apply` method replaces any existing conditions with the new date range conditions and emits an `onApply` event to signal that the filter has been updated.

## Usage

The `DateRangeFilter` class is useful for scenarios where you need to filter records based on a specific range of dates. By applying two date conditions, you can filter datasets by time periods, such as filtering events within a particular month or year.

### Example Usage

To filter data where the `created_at` date is between January 1, 2020, and December 31, 2020:

```typescript
const dateRangeFilter = new DateRangeFilter(
  "created_at",
  "Creation Date Range"
);
dateRangeFilter.apply(
  new Date("2020-01-01"),
  ComparisonOperation.GreaterThanOrEqual,
  new Date("2020-12-31"),
  ComparisonOperation.LessThanOrEqual
); // Filters records between January 1, 2020, and December 31, 2020.
```
