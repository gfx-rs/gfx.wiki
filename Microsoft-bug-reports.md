@kvark

D3D12/Unreported:
  - WARP uses CPU descriptors after `CopyDescriptors` call, see https://github.com/gfx-rs/wgpu/issues/1002

D3D12/AMD (reported):
  - Partial texture updates are not flushed, see https://github.com/gfx-rs/wgpu/issues/1306