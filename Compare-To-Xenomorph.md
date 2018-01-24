Watching https://www.youtube.com/watch?v=oRLkb6mqvVM to see how Xenomorph design is different than Bones.

* Xenomorph schema is JSchema[A] => Json, Bones is DataDefinition => ValidationNel[Error, Json]
* Xenomorph Applicative Functors are objects, Bones are classes that hold data.  Xenomorph Holds data in 
* Xenomorph uses existentially captured linked list to capture a grouping (sum type) of properties (described here: https://youtu.be/oRLkb6mqvVM).  Bones makes you declare all type parameters on the type of group and has the whole "22 type parameter" problem.