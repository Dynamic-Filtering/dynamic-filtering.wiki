# Operation filter

## Overview

The `AbstractOperationFilter` class is an **abstract** class that represents a filter supporting operations such as comparison, equality, or "like" operations. This class restricts the filter to only one condition per instance, ensuring that filters remain focused on a single operation at a time.

### Class: `AbstractOperationFilter`

This class is generic and uses two type parameters:

- `T`: The data type that the filter operates on (e.g., `string`, `number`, `Date`).
- `R`: The type of operation that the filter supports. This could be one of the following:
  - `ComparisonOperation`
  - `EqualOperation`
  - `LikeOperation`

### Constructor

```typescript
constructor(column: string, label: string, conditions?: Condition[])
```

#### Parameters:

- `column: string`: The name of the column or field that the filter applies to.
- `label: string`: The label or display name for the filter.
- `conditions?: Condition[]`: An optional array of conditions to initialize the filter with. This array must contain at most one condition.

#### Throws:

If more than one condition is provided, the constructor throws a `RangeError` because this filter supports only a single condition.

### Methods

#### `apply` (public)

```typescript
apply(value: T, operation: R): void;
```

- **Type:** `void`
- **Description:** Applies a new condition to the filter. This method sets a new condition using the provided value and operation, overwriting any existing condition, and emits the `onApply` event.
- **Parameters:**
  - `value: T`: The value to be used for filtering.
  - `operation: R`: The operation to apply (e.g., comparison, equality, or "like" match).

## Usage

The `AbstractOperationFilter` class is designed to allow filtering based on a single condition using a variety of operations such as comparison or equality. It is especially useful in cases where only one filtering condition is necessary at a time.

### Example Usage

Suppose you want to create a filter for selecting users based on their name using a "like" operation ([see here](string-operation-filter)):

```typescript
class NameFilter extends AbstractOperationFilter {
  // Additional custom methods can be added here
}

const nameFilter = new NameFilter("name", "Name Filter");
nameFilter.apply("John", LikeOperation.Like); // Filters for names that are similar to "John"
```

<!-- # Operation filters

An operation filter is a type of filter that allows you to perform a **single** operation for a given value and column. For example, a [string operation filter](string-operation-filter) allows you to perform various operations such as a like, equal, and not equal.

Within dynamic filtering, there are several implementations for operation filters. This is because not every type of operation filter is the same. For example, a [string operation filter](string-operation-filter) can perform a like operation that is unique to that type of operation filter. Besides being different in the types of operations operation filters can perform, operation filters also share logic. Because of these reasons, we have created an `AbstractOperationFilter`. This abstraction houses all shared logic and properties that an operation filter possesses.

## Definition

An operation filter is a type of filter and thus inherits from the abstract `Filter` class. But where an operation differs from the abstract `Filter` class is its methods. Like most filters, the operation filter has an apply and reset:

- The apply function is used for adding the specified condition to the list of conditions.
- The reset function is used for removing stored conditions from the list of conditions.

Removing the stored condition from the list of conditions is not specific to the implementing type of the operation filter and thus is defined within the `AbstractOperationFilter` class. The apply function differs for each type of operation filter that implements the `AbstractOperationFilter` and therefore must be implemented/overridden by the concrete class. The `AbstractOperationFilter` does however give a base implementation of this method. The resulting class looks as follows:

<p align="center">
<img src="https://github.com/user-attachments/assets/ad3ec8d6-fe4c-4766-aa8b-62520cfb386c" alt="Abstract operation filter"/>
</p>

## Usage

The `AbstractOperationFilter` class is abstract and can therefore not be instantiated directly. To use an abstract operation filter you would have to instantiate an implementing type ([`StringOperationFilter`](string-operation-filter), [`NumberOperationFilter`](number-operation-filter) or, [`DateOperationFilter`](date-operation-filter)) or create an implementation that extends the `AbstractOperationFilter` class. -->
