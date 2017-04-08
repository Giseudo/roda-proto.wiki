* Event Bus
* Entity
  * Scene: Camera + Actors
  * Actor: Active + Name + Transform + Parent + Children
    * Camera: Viewport + Pawn
    * Static: Sprite
    * Pawn: Sprite + Collider + Agent = Flying
      * CharacterPawn = Grounded
* Component
  * Transform
  * Sprite
  * Viewport: VisibleActors
  * Agent
  * Rigidbody
  * Trigger
  * Collider
    * BoxCollider
    * SphereCollider
    * PolygonCollider
  * Controller
    * PlayerController: Pawn
    * AIController: Pawn
  * Animator
* System
  * DrawSystem: Transform, Sprite
  * AnimationSystem: Sprite, Animator
  * MovementSystem: Controller
  * ParentSystem: Parent, Children
  * WorldSystem: Camera, Actors