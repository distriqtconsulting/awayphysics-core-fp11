# AwayPhysics

**AwayPhysics** is an open-source 3D physics library for [Away3D 4](https://github.com/distriqt/away3d-core-fp11), wrapping the C++ [Bullet Physics Engine](https://github.com/bulletphysics/bullet3) (compiled via CrossBridge) for ActionScript 3 and Adobe AIR, packaged via [apm (AIR Package Manager)](https://github.com/airsdk/apm).

This repository is a fork of [away3d/awayphysics-core-fp11](https://github.com/away3d/awayphysics-core-fp11) (based on the `dev` branch) adding `apm` build and release packaging.

## Installation

### Using `apm` (Recommended)

Install the precompiled **SWC** package (automatically installs the `away3d` `4.1.x` dependency):

```bash
apm install awayphysics
```

### Manual Installation

Download the `.airpackage` from [GitHub Releases](https://github.com/distriqt/awayphysics-core-fp11/releases) and add both `awayphysics.swc` (AS3 wrapper) and `awayphysics-bullet.swc` (CrossBridge Bullet Physics runtime) to your project alongside `away3d.swc`.

> **Requirement:** Requires Away3D `4.1.x` and Adobe AIR / Stage3D.

## Quick Start

```actionscript
import away3d.entities.Mesh;
import away3d.materials.ColorMaterial;
import away3d.primitives.CubeGeometry;

import awayphysics.collision.shapes.AWPBoxShape;
import awayphysics.dynamics.AWPDynamicsWorld;
import awayphysics.dynamics.AWPRigidBody;

import flash.geom.Vector3D;

// 1. Initialize the physics world
var physicsWorld:AWPDynamicsWorld = AWPDynamicsWorld.getInstance();
physicsWorld.initWithDbvtBroadphase();
physicsWorld.gravity = new Vector3D(0, -10, 0);

// 2. Create a visual mesh and matching rigid body
var mesh:Mesh = new Mesh(new CubeGeometry(100, 100, 100), new ColorMaterial(0x3399ff));
var shape:AWPBoxShape = new AWPBoxShape(100, 100, 100);
var body:AWPRigidBody = new AWPRigidBody(shape, mesh, 1);
body.position = new Vector3D(0, 500, 0);
physicsWorld.addRigidBody(body);

// 3. Step the simulation in your render loop
physicsWorld.step(1 / 60);
```

## Building from Source

Requires [Apache Ant](https://ant.apache.org/), an [Adobe AIR SDK](https://airsdk.harman.com/) (`AIR_HOME` environment variable), and [apm](https://github.com/airsdk/apm).

```bash
# One-time setup on a clean Ant install (downloads ant-contrib)
ant bootstrap

# Compile dist/awayphysics.swc (installs away3d dependency via apm if needed)
ant swc

# Build the SWC AIR package into dist/
ant

# Remove generated build outputs
ant clean
```

## Credits

- **AwayPhysics:** The Away Foundation & The Away3D Team ([away3d/awayphysics-core-fp11](https://github.com/away3d/awayphysics-core-fp11))
- **Bullet Physics:** Erwin Coumans ([bulletphysics.org](https://pybullet.org/))

## License

AwayPhysics is distributed under the **Apache License, Version 2.0** (wrapping Bullet Physics under the **zlib license**). See [LICENSE](LICENSE) for full details.
