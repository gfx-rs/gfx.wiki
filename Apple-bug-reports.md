**kvark**:
  - ~~_39726760_~~: getting the maximum command buffer count supported by a queue
    - closed as fixed (the constructor now properly respects the given maximum)
    - but no actual query is added
  - ~~_44665087_~~: discard command buffers
    - use autorelease pool
  - _39939902_: document thread safety
  - _40708496_: overheating with GPU capture open
  - ~~_40574782_~~: viewport depth ranges
    - only affects macOS 10.13 and earlier on Intel GPUs
    - workaround provided
  - _40849018_: depth copies
  - _40355147_: format aliasing for texture copies
  - _40769756_: slice aliasing for layered rendering
  - _40772035_: rgba32 clears
  - ~~_40918896_~~: shader internal compiler error
    - fixed in 10.14
    - no workaround available, but it seems to mostly occur when using function constants in a particular way - may need to disable or heavily restrict usage of specialization constants in versions less than 10.14
  - _41773990_: non-tracking command buffer still releases the resources used
  - _41852798_: command buffer releases the tracked resources twice
  - _43471372_: driver PSO caching effect on performance
  - _44082896_: dual-source blending on Intel
  - _48871262_: display stuttering with no v-sync
  - _48911699_: multi-layer depth on NVidia
  - _6121407_: memory stomp with `MTLCaptureManager`
  - _7469288_: atomic operations are ignored in the fragment shader
  - ~~_FB7701997_~~: depth testing not working
    - invalid test case, everything works properly otherwise
  - _FB8247902_: debug shaders linked with `newLibraryWithSource`

**grovesNL**:
  - ~~_40476045_~~: "cannot have global constructors (`llvm.global_ctors)" in compute
    - closed as duplicate of _35908470_
    - should be available in macOS 10.14 beta
  - _40506294_: querying support between feature sets/OS versions/how to know whether certain selectors such as [`buffers`](https://developer.apple.com/documentation/metal/mtlcomputepipelinedescriptor/2879269-buffers?language=objc) are available)
  - ~~_40152566_~~: clarification on `copyFromBuffer` 4-byte alignment
    - 1-byte aligned copies did not warn on certain devices
    - Apple states that these are not tested and may or may not succeed
  - _40302473_: Metal validation enforces a pixel format to be set despite nil fragmentFunction and no color attachments/depth/stencil
  - _40244028_: clarification on `mipmapLevelCount` for `MTLTextureType1D` in `MTLTextureDescriptor`
    - validation error states that `'MTLTextureDescriptor requests a mipmapLevelCount of 9 but the texture type MTLTextureType1D requires that mipmapLevelCount is 1` but the documentation does not seem to explicitly state this anywhere
  - ~~_39726960_~~: clarification on limits for `newCommandQueueWithMaxCommandBufferCount`
    - same as ~~_39726760_~~
  - _39822474_: clarification on maximum texture size/how to query
    - textures larger than stated maximum buffer size are possible
  - ~~_43707452_~~: clarification of `lodAverage` macOS support
    - `lodAverage` isn't supported on macOS at all

**Vulkan Portability subroup**
  - https://github.com/KhronosGroup/Vulkan-Portability/wiki/List-of-Vulkan-compatible-feature-requests-to-Apple