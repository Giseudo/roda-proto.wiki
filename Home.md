* Event Bus
* Entity
  * Actor: Transform
  * Camera: Transform + Viewport + Pawn
  * Pawn: Transform + Sprite + Agent
    * PlayerPawn
    * AIPawn
  * Controller
    * PlayerController: PlayerPawn
    * AIController: AIPawn
    * Animation: Animator
* Component
  * Transform
  * Sprite
  * Viewport
  * Agent
  * Rigidbody
  * Collider
    * BoxCollider
    * SphereCollider
    * PolygonCollider
  * Controller
    * PlayerController
    * AIController
  * Animator
* System
  * DrawSystem: Transform, Sprite
  * AnimationSystem: Sprite, Animator
  * MovementSystem: Controller