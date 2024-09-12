The original idea of the dynamic filtering project was to find a way to uniformly handle various types of filters. The way we tried to achieve this is by finding an abstraction for a filter that fits several (if not most) filter types. The base of this abstraction lies in the thought that most filters can be thought of as being one or multiple condition(s). A condition is a building block for supporting abstract filters. It consists of a column, operation, and value:

<p align="center">
<img src="https://github.com/user-attachments/assets/f817ce17-a403-4c25-823d-3dd9ed6cea2d" alt="Filter">
</p>

Looking at this definition might make you wonder what the types of an operation and value are. A value can be any type you define. The most common are a string, date, number, or any other primitive type. The operation property is special since it is limited to three types of operations. These are the EqualOperation(s), ComparisonOperation(s) and LikeOperation:

<p align="center">
<img src="https://github.com/user-attachments/assets/bf941100-507f-41c9-b6d5-8961aaa88e9c" alt="Filter">
</p>

The distinction between these operations is made since not all operations are relevant to all types of filters. For example, a filter that handles numbers will most likely have nothing to do with the like operation. But how does all of this relate to filters? Well, with these building blocks, we can create an abstraction of what a filter looks like:

<p align="center">
<img src="https://github.com/user-attachments/assets/adca3648-89f2-45e4-bae6-6a9ce059f679" alt="Filter">
</p>

A filter (usually) is limited to a specific column, has a label for display purposes but most importantly consists of one or multiple conditions. We have also defined some methods and events that are used to perform specific logic and hook into changes. What we end up with looks as follows:

<p align="center">
<img src="https://github.com/user-attachments/assets/5d74e444-fc9b-475c-88a6-20699d3dbd54" alt="Building blocks">
</p>

With all of these building blocks in place, we can start defining actual filter implementations.