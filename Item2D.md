## Breakdown
Item 2D is the base Item class for the 2D portion of the game engine. This class defines what makes up an Item, that is the Items Position in a Vector2, the Items Texture, and the Items name.
## Constructor
`The Item2D Constructor is public Item2D(String name, Texture texture, DebugUtil debug){}`

This means the when creating an item you must provide a name, a texture for the Item, as well as the debugger(this will be changed however)
## Class Variables

`private Texture texture` - the texture for the item

`private String name` - the name of the item

`private Vector2 pos` - the position of the item

## Getters
There are many getters for the Item2D base class:

`getTexture()` | Return type: Texture - returns the Items texture to the requester

`getName()` | Return type: String - returns the name of the Item

`getxPos()` | Return type: float - returns the items x position

`getyPos()` | Return type: float - returns the items y position

`getPos()` | Return type: Vector2 - returns the items current position

## Setters

`setTexture(Texture texture)` - takes in a texture as an argument and changes the texture for the item

`setName(String name)` - takes in a String as an argument and changes the name of the item to that passed in argument

`setxPos(float xPos)` - takes in a float for the new x position and sets the items position to the new x position

`setyPos(float yPos)` - takes in a float for the new y position and sets the items position

`setPos(Vector2 pos)` - takes in a vector 2 for the argument and sets the items new position

## Other methods

`draw(Batch batch)` - draws the item to the screen and takes in a batch for the drawing

## Creating an Item

An item 2D can be created in the ItemManager class or another class of choosing.

Code:

`public Item2D [item]`

`[item] = new [ItemClass]("[Item Name]", [texture], [debug]);`

Or

`Item2D [item] = new [ItemClass]("[Item Name]", [texture], [debug]);`

Example:

`public Item2D axe;`

`axe = new ItemAxe("Axe", textureManager.star, debug);`

Or

`Item2D axe = new ItemAxe("Axe", textureManager.star, debug);`

Along side this it is recommended that the new item be a seprate class from Item2D but instead extends it.

Code:
```
public class [ItemName] extends Item2D {

	public [ItemName](String name, Texture texture, DebugUtil debugUtil) {

		super(name, texture, debugUtil);

	}

}
```
Example:
```
public class ItemAxe extends Item2D {

	public ItemAxe(String name, Texture texture, DebugUtil debugUtil) {

		super(name, texture, debugUtil);

	}

}
```
