An empty `GameObject` should be created to bind this script.

### `NaturalObject`
An abstract class created to model an object in the game. `PlantObject` and `AnimalObject` inherit it. The object class like `TreeObject` inherits those classes again.

### Usage
Firstly, creating an object (`TreeObject` used as example here) `TreeObject treeObject = gameObject.AddComponent<TreeObject>();`

Secondly, adding parameters to the object created `treeObject.InitializeParam(0, "aaa", new Vector3(0, 4, 0), Quaternion.identity);'

Finally, adding the object to the object list ` Instance.AddObject(treeObject);`