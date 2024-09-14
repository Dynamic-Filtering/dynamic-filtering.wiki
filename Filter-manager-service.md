# Filter manager service

## Overview

The `FilterManagerService` class manages an internal collection of filters and provides mechanisms to interact with, manipulate, and retrieve the active filters and their conditions. It is designed for scenarios where filtering logic is applied to datasets, and filters need to be tracked or updated dynamically. The service supports filtering by various operations such as `ComparisonOperation`, `EqualOperation`, and `LikeOperation`.

## Class: `FilterManagerService`

### Properties

#### `internalFilters` (private)

```typescript
private internalFilters: WritableSignal<Filter<unknown, ComparisonOperation | EqualOperation | LikeOperation>[]>
```

- **Type:** `WritableSignal`
- **Description:** Holds the internal array of filters. This property is used internally for managing the state of the filters.
- **Default value:** An empty array (`[]`).

#### `filters` (public)

```typescript
public filters: Signal<Filter<unknown, ComparisonOperation | EqualOperation | LikeOperation>[]>
```

- **Type:** `Signal`
- **Description:** A read-only signal exposing the current filters. This provides a way to observe the filters without allowing direct mutation.
- **Linked to:** `internalFilters.asReadonly()`

#### `activeFilters` (public)

```typescript
public activeFilters: Signal<Filter<unknown, ComparisonOperation | EqualOperation | LikeOperation>[]>
```

- **Type:** `Signal`
- **Description:** A computed signal that dynamically provides a list of **active** filters, i.e., filters that contain conditions with valid values.
- **Computation logic:** Filters are considered active if all of their conditions have a non-`undefined` value.

#### `activeConditions` (public)

```typescript
public activeConditions: Signal<Condition<unknown, ComparisonOperation | EqualOperation | LikeOperation>[]>
```

- **Type:** `signal`
- **Description:** A computed signal that extracts and flattens the list of conditions from all active filters. This provides a view of all conditions currently in effect.

### Methods

#### `setFilters` (public)

```typescript
public setFilters(
    filters: Filter<unknown, ComparisonOperation | EqualOperation | LikeOperation>[]
): void
```

- **Description:** Replaces the current array of filters with a new array of filters and updates the internal state. This method notifies any descendants that are dependent on the filter list.
- **Parameters:**
  - `filters`: An array of filter objects.
- **Returns:** void

#### `addFilter` (public)

```typescript
public addFilter(
filter: Filter<unknown, ComparisonOperation | EqualOperation | LikeOperation>
): void
```

- **Description:** Adds a new filter to the existing array of filters. This method notifies any descendants that are dependent on the filter list.
- **Parameters:**
  - **filter:** A filter object to be added to the list.
- **Returns:** void

#### `notify()` (public)

```typescript
public notify(): void
```

- **Description:** Triggers an update in the internal state of internalFilters. This is useful when changes need to be broadcasted without altering the filter list.
- **Returns:** void

## Usage

The `FilterManagerService` class provides functionality for managing a dynamic array of filters. It can be used in applications where the filtering logic needs to be monitored for changes.

### Example Usage

```typescript
const filterManager = new FilterManagerService();

// Set initial filters
filterManager.setFilters([
  {
    /* filter configuration */
  },
]);

// Add a new filter
filterManager.addFilter({
  // filter object with conditions
});

// Get active filters
const activeFilters = filterManager.activeFilters();
```

## Remarks

- **Signals:** The service uses reactive programming patterns (Signal and WritableSignal), which allow efficient reactivity. Changes to the filters trigger updates to the dependent computed signals (activeFilters, activeConditions).
- **Filtering logic:** The filters are deemed active if they contain at least one condition, and all conditions have a defined value.
