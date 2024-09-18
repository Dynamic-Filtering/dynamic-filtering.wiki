# Operation filters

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

The `AbstractOperationFilter` class is abstract and can therefore not be instantiated directly. To use an abstract operation filter you would have to instantiate an implementing type ([`StringOperationFilter`](string-operation-filter), [`NumberOperationFilter`](number-operation-filter) or, [`DateOperationFilter`](date-operation-filter)) or create an implementation that extends the `AbstractOperationFilter` class.
