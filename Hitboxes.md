# Summary
Hitboxes are `GameObject` in a hitbox layer which have the following Components:
* `Hitbox`
* `Rigidbody`
* `Collider`

`Hitbox` Component have a `GroupId`, to be grouped by a `HitboxController`.

There are hitbox prefabs, which can be added. Be sure to change the `layer`.

# Collisions
Colliders on hitboxes are triggers. `OnTrigger` `MonoBehaviour` messages *which collide with other Hitbox* are bubbled up via public `UnityEvent<Hitbox, Hitbox>`.

# HitboxController
`HitboxController` cache all child `Hitbox` component in the actor, and allow access to them in "groups" via their `GroupId`.