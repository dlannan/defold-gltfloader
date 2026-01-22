# defold-gltfloader
GLTF loader lua library for Defold, that loads in gltf and glb files at runtime.

Originally based on https://github.com/dlannan/defold-cgltf

Will create cgltf loader when the C++ api is a little more suited.

## Overview

The loader is being built to be able to load gltf/glb files at runtime (esp in the web). 

A dev diary is being kept here for comments, ideas or issues:

https://forum.defold.com/t/cgltf-loader-extension/82250

## Usage

The api is intended to be as simple as possible. There are two main portions of the API:
- The library allows for loading gltf and glb into a model table 
- The model table can then be processed, materials and textures assigned and animations managed.

The general use will be (to be updated on completion):

Load a file into a model table using the lib
Process the gltf passing in your provided material and other options.
The returned gameobject uri can then be used as per normal in Defold.

Note: Animation is not yet considered, and may need some special operations to work cleanly.