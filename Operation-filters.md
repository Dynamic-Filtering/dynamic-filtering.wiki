# Operation filters

An operation filter is a type of filter which allows you to perform a **single** operation for a given value and column. For example, a [string operation filter](string-operation-filter) allows you to perform a set of operations such as a like, equal and not equal.

Within dynamic filtering there are several implementations for operation filters. This is because not every type of operation filter is the same. For example, a [string operation filter](string-operation-filter) can perform a like operation which is unique to that type op operation filter. Besides being different in the types of operations operation filters can perform, operation filters also share logic. Because of these reasons we have created an `AbstractOperationFilter`. This abstraction houses all shared logic and properties which an operation filter posses.

## Definition

An operation filter is a type of filters and thus inherits from the abstract `filter` class. But where an operation differs from the abstract `filter` class is its methods. Like most filters the operation filter has a apply and reset:

- The apply function is used for adding the specified condition to the list of conditions.
- The reset function is used for removing stored condition from the list of conditions.

Removing the stored condition from the list of conditions is not specific to the implementing type of the operation filter and thus is defined within the `AbstractOperationFilter` class. The apply function differs for each type of operation filter which implements the `AbstractOperationFilter` and therefore must be implemented/overriden by the concrete class. The `AbstractOperationFilter` does however give a base implementation of this method. The resulting class looks as follows:
