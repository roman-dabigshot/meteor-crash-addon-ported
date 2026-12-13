# Meteor Crash Addon — port to Meteor 26.3 / MC 26.3

Status: **build-config port only**. Deep API fixes not attempted.

## Done
- gradle.properties: MC 26.3, Meteor 26.3-SNAPSHOT, fabric-loader 0.19.5, yarn 26.3.
- build.gradle: fabric-loom 1.18-SNAPSHOT, modernized property syntax, Gradle 9.8.0.
- fabric.mod.json uses @mc_version@.

## Not done
- All crash modules use MC 1.21.11-era packet constructors and component APIs; MC 26.3 is a major jump. (MNW) heavy.
- Requires JDK 25.

## Note
Mechanical scaffold only. Not build-tested.
