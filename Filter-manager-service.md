# Filter Manager Service

## Overview

The `FilterManagerService` class manages an internal collection of filters and provides reactive streams to interact with, modify, and retrieve active filters and their conditions. It is designed for scenarios where filtering logic is applied to datasets, and filters need to be tracked or updated dynamically. The service also manages subscriptions to filter events and provides proper disposal mechanisms to avoid memory leaks.

## Class: `FilterManagerService`

### Properties

#### `filters$` (public)

```typescript
public filters$: Observable<Filter<unknown, Operation>[]>;
```

- **Type:** `Observable<Filter<unknown, Operation>[]>`
- **Description:** An observable stream exposing the current filters. This allows observation of the filters without allowing direct mutation.

#### `activeFilters$` (public)

```typescript
public activeFilters$: Observable<Filter<unknown, Operation>[]>;
```

- **Type:** `Observable<Filter<unknown, Operation>[]>`
- **Description:** An observable stream that provides a list of **active** filters, i.e., filters that contain at least one condition and have all conditions with defined values.

#### `activeConditions$` (public)

```typescript
public activeConditions$: Observable<Condition<unknown, Operation>[]>;
```

- **Type:** `Observable<Condition<unknown, Operation>[]>`
- **Description:** An observable stream that extracts and flattens the list of conditions from all active filters. This provides a view of all conditions currently in effect.

### Methods

#### `setFilters` (public)

```typescript
public setFilters(filters: Filter<unknown, Operation>[]): void;
```

- **Description:** Replaces the current array of filters with a new array of filters and updates the internal state. This method notifies any listeners that are dependent on the filter list.
- **Parameters:**
  - `filters`: An array of filter objects to replace the current filters.
- **Returns:** void

#### `addFilter` (public)

```typescript
public addFilter(filter: Filter<unknown, Operation>): void;
```

- **Description:** Adds a new filter to the existing array of filters. This method notifies any listeners that are dependent on the filter list.
- **Parameters:**
  - `filter`: A filter object to be added to the list.
- **Returns:** void

#### `removeFilter` (public)

```typescript
public removeFilter(index: number): void;
```

- **Description:** Removes a filter from the collection of filters by its index. The filters are updated to reflect the removal.
- **Parameters:**
  - `index`: The index of the filter to be removed.
- **Returns:** void

#### `resetFilters` (public)

```typescript
public resetFilters(): void;
```

- **Description:** Resets all filters by calling their `reset` method, clearing all conditions within the filters.
- **Returns:** void

#### `dispose` (public)

```typescript
public dispose(): void;
```

- **Description:** Disposes of the service by completing the internal `destroy$` subject. This method should be called when the service is no longer needed to properly clean up subscriptions and avoid memory leaks.
- **Returns:** void

### Private Methods

#### `isActiveFilter` (private)

```typescript
private isActiveFilter(filter: Filter<unknown, Operation>): boolean;
```

- **Description:** Determines if a filter is active. A filter is considered active if it has at least one condition and all of its conditions have defined values.
- **Parameters:**
  - `filter`: The filter object to check.
- **Returns:** `boolean` - `true` if the filter is active, otherwise `false`.

#### `setupFilterListeners` (private)

```typescript
private setupFilterListeners(): void;
```

- **Description:** Sets up listeners for the `onReset` and `onApply` events of each filter. Uses the `takeUntil` pattern to automatically unsubscribe when the service is disposed, ensuring proper memory management.

#### `notifyFilterChange` (private)

```typescript
private notifyFilterChange(): void;
```

- **Description:** Notifies subscribers of a change in the filters by creating a new array reference, triggering an update to the filter-related observables.

### Usage

The `FilterManagerService` class provides functionality for managing a dynamic array of filters. It can be used in applications where the filtering logic needs to be monitored for changes, such as interactive data tables.

#### Example Usage

```typescript
const filterManager = new FilterManagerService();

// Set initial filters
filterManager.setFilters([
  {
    // filter configuration
  },
]);

// Add a new filter
filterManager.addFilter({
  // filter object with conditions
});

// Get active filters
const activeFilters$ = filterManager.activeFilters$;

// Reset filters
filterManager.resetFilters();

// Dispose of the service when it's no longer needed
filterManager.dispose();
```

### Remarks

- **Reactive Programming:** The service uses reactive programming patterns (`Observable`), allowing efficient reactivity. Changes to the filters trigger updates to the dependent observables (`filters$`, `activeFilters$`, `activeConditions$`).
- **Memory Management:** The use of `takeUntil` with the `destroy$` subject ensures proper cleanup of subscriptions, preventing memory leaks.
- **Filtering logic:** Filters are considered active if they contain at least one condition, and all conditions have a defined value.
