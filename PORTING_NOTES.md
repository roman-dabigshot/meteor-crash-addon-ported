# Meteor Crash Addon — port to 1.21.11

Status: **partial port**. Build config + mechanical fixes done; deep MC API fixes remain.

## Done
- gradle.properties: MC 1.21.11, yarn +build.6, loader 0.18.2, Meteor 1.21.11-SNAPSHOT.
- build.gradle: fabric-loom 1.17-SNAPSHOT, Gradle 9.7.1, java/targetCompatibility modernized, archivesBaseName -> base.archivesName.
- gradle-wrapper: 9.7.1.
- `AbstractInventoryScreen` -> `HandledScreen` (ContainerCrash).
- `GameProfile.getName()` -> `GameProfile.name()` (MessageLagger).
- fabric.mod.json uses @mc_version@.

## Remaining compile errors (~28)
- `getPos()` removed on Entity/ClientPlayerEntity (EntityCrash, MovementCrash) -> needs Vec3d accessor.
- `selectedSlot` now private in PlayerInventory (CrashItemCommand, BookCrash).
- `AbstractInventoryScreen` removed (ContainerCrash) — partially fixed.
- `PlayerMoveC2SPacket.PositionAndOnGround/Full/OnGroundOnly` constructor signature changes.
- `PlayerInteractItemC2SPacket(Hand,int)` -> needs floats.
- `VehicleMoveC2SPacket(Entity)` -> now (Vec3d,float,float,boolean).
- `ItemStack.set(ComponentType<TypedEntityData>, NbtComponent)` type mismatch (CrashItemCommand, CreativeCrash).
- `RecipeResultCollection.getRecipes(boolean)` removed (CraftingCrash).
- `ClickSlotC2SPacket` int->short conversions (ErrorCrash, LecternCrash, WindowCrash).
- `PlayerInteractItemC2SPacket(Hand,int)` (SequenceCrash).
- `CraftRequestC2SPacket` recipe type mismatch (CraftingCrash).
- `PacketSpammer` OnGroundOnly boolean count.

## Features likely (MNW)
- All crash modules that send malformed packets (AACCrash, EntityCrash, MovementCrash, PacketSpammer, etc.) — MC 1.21.11 packet constructors changed; need per-call updates.
- CrashItemCommand / CreativeCrash — item data component API changes.
- CraftingCrash / WindowCrash / LecternCrash / ErrorCrash — slot/recipe API changes.

## Note
Mechanical port without in-game testing. Verify before publishing.
