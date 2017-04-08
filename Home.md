* Event Bus
* Entity
  * Actor: Transform
  * Camera: Transform + Viewport + Pawn
  * Pawn: Transform + Sprite + Agent
    * PlayerPawn
    * AIPawn
  * Static: Transform + Sprite
    * Particle: Transform
    * FogParticle
    * FireParticle
    * WindParticle
    * SnowParticle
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
  * Proccess
    * DelayProccess
  * Controller
    * PlayerController
    * AIController
  * State
  * Animator: Animations
* System
  * DrawSystem: Transform, Sprite
  * AnimationSystem: Sprite, Animator
  * MovementSystem: Controller
  * ProcessSystem: Process
  * StateSystem: State