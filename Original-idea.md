The original idea of the dynamic filtering project was to find a way to uniformly handle various types of filters. The way we tried to achieve this is by finding an abstraction for a filter that fits several (if not most) filter types. The base of this abstraction lies in the thought that most filters can be thought of as being one or multiple condition(s). 

A condition is a building block for supporting abstract filters. It consists of a column, operation, and value.

![Dynamic Filtering-02-09-2024](https://github.com/user-attachments/assets/f817ce17-a403-4c25-823d-3dd9ed6cea2d)

Looking at this definition of a condition might make you wonder what the types of an operation and value are. A value can be any type you define. The most common are a string, date, number, or any other primitive type. The operation property is special since it is limited to three types of operations. These are the EqualOperation(s), ComparisonOperation(s) and LikeOperation. 

![Operation types](https://github.com/user-attachments/assets/bf941100-507f-41c9-b6d5-8961aaa88e9c)

The distinction between these operations is made since not all operations are relevant to all types of filters. For example, a filter that handles numbers will most likely have nothing to do with the like operation.