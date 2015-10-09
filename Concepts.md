# Essential Concepts

## Learning Objective

Represents a skill or piece of knowledge. The level of granularity can be very coarse (Object oriented programming in Java) or very fine (Implement a lazy Singleton in Java).

An objective can have as many sub-objectives as needed. Also, a single fine-grained objective (Trigonometry) can be part of many coarser-grained objectives (Euclidean geometry, Game programming...), allowing the creation of transdisciplinary objectives.

Every objective belongs to a single [Category](https://github.com/Cortexio/AdapTeach/wiki/Concepts#category).

## Assessment

A quiz, MCQ, simulation... any kind of activity which can prove a learner's ability to apply the knowledge or skill represented by an [objective](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective). Typically, it is a simple question for which the correct answer is not open to interpretation.

Every assessment is related to :
* one or more of assessed [objectives](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective)
* a list of prerequisites (which are themselves [objectives](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective))

# Secondary Concepts

## Category

To easily navigate through [objectives](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective), they are organized in categories. There are two kinds of categories :
* Root categories (Computer Science, Math, Biology...)
* Branch categories (Java programming, Sort algorithms...)

Every category has a single parent, unless it is a Root category, in which case it has no parent.

## Control Group

One of the problems of MCQs is the learner's ability to remember the correct answer without necessarily understanding the reasoning behind it. This problem can be mitigated by creating a vast number of [assessments](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment) for every single [objective](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective), which is a very costly solution. Another way to solve the problem is to create several [assessments](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment) where the question is almost identical, but the correct answer is different.

When creating [assessments](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment), a contributor has the option to arrange them into control groups. An [assessment](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment) can be part of only one control group, and to be useful a control group needs at least two [assessments](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment).

In practice, the only added value of a control group is to allow several [assessments](https://github.com/Cortexio/AdapTeach/wiki/Concepts#assessment) to be edited simultaneously.

## Resource

Represents an external article, video, image... Simply put, a Resource is a link between one or more [learning objectives](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective) (internal) and a URL (external). When a contributor creates a Resource, he is saying "This youtube video provides a great explanation for the knowledge represented by [Objective]([learning objectives](https://github.com/Cortexio/AdapTeach/wiki/Concepts#learning-objective)) XYZ". 