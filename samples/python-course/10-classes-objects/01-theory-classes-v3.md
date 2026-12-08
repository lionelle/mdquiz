---
id: m10-theory-classes-v3
title: Classes & objects (concepts)
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A class is a blueprint that describes attributes and methods; an object is a specific instance created from that class."
    correct: true
  - text: "Attributes are variables that belong to an object; methods are functions defined inside a class that operate on those attributes."
    correct: true
  - text: "The `__init__` method (the constructor) runs automatically when a new object is created, to set the object's initial attributes."
    correct: true
  - text: "`self` is a keyword the programmer must type explicitly every time a method is called, such as `my_backpack.self.add_item(\"textbook\")`."
  - text: "Two objects created from the same class always share the exact same attribute values."
feedback:
  general: "A class is the blueprint; an object is an instance built from it. Methods live inside the class and act on an object's attributes, and `__init__` (the constructor) runs automatically to set those attributes when the object is created. Python passes `self` automatically - you never supply it yourself when calling `obj.method(...)` - and separate objects keep independent attribute values even though they came from the same class."
---

Select **all** statements that are true about classes and objects in Python.
