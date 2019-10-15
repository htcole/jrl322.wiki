Locate the Script in the main folder for the full code. Below is a step by step version.

* Create new c# code and call it PlayerController
* Drag your new script onto the ball sprite or into the add component area of the ball sprite. Either will work.
* Doubleclick to open or drag and drop the script into the code editor you want to use. Most editors should work. I am using visual studio, but Atom works fine. Brackets sometime presents and issue.
* Set up variables inside of the public class: <br>
`public float speed = 5f;
private float movement = 0f;
private RigidBody2d rigidBody;`
* Go to inside of the start method and add <br>
`rigidBody=GetComponent<Rigidbody2D> ();`
* Go to update method and add <br>
`movement = Input.GetAxis ("Horizontal");
Debug.Log (Movement);` <br>
* If you are in Unity and look at file, edit, input method you can see our movement methods are already there. So we don't actually need to specify the code for this. We just need to get it. <br>
* Delete Debug.Log (Movement); <br>
* add under movement <br>
`rigidBody.velocity = new Vector2 (movement*speed, rigidBody.velocity.y);'
* This method is slow because movmement while no keys are pressed is 0. Instead we can do this only when keys are pressed.
* Add above rigidBody
