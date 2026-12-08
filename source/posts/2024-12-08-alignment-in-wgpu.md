layout = "post"
title = "Alignment in wgpu"
created = "2024-12-08"
updated = "2026-11-30"
tags = "#wgpu #rust #c++"
markdown = """
**I've** been hitting my head against the wall, trying to understand alignment in **wgpu** uniforms. This post is basically my notes and tests on **wgpu** alignment. I thought it might prove useful for others as well.

I used [this page](https://www.w3.org/TR/WGSL/#alignment-and-size) a lot, it has a lot of useful information. Instant surprise, `bool` in **WGSL** is 4 bytes. But then it does not really matter in this context since you cannot use it in a uniform.

```wgsl
struct WrongUniform {
    flag: bool
}

@group(0) @binding(0)
var<uniform> wrong_uniform: WrongUniform;
```

For example the shader above will throw an error at runtime complaining that the type is not host-shareable. It does not mention which type though.

### The Problem
Rust and WGSL alignment rules are different. A `vec3<f32>` in WGSL has align of 16, but its Rust counterpart `[f32; 3]` has align of 4. So the same struct written in both languages can end up with a different layout, and the bytes we send from Rust don't land where the shader expects them.

### Rust and C++ Layout
Let's remember Rust and C++ alignment first. Rust, similar to C++, has two rules for size and alignment. Alignment of a struct is the maximum alignment of any member, and size is rounded up to a multiple of that alignment, so array elements stay aligned.

```cpp
// C++
struct A {
    uint8_t a;
    uint32_t b;
    uint8_t c;
};
```
The C++ struct above has align of 4 since uint32_t is 4 bytes, and size of 12.
```rust
// Rust
struct A {
    a: u8,
    b: u32,
    c: u8,
}
```
The Rust struct above also has align of 4 since u32 is 4 bytes, but its size is 8. I said that Rust and C++ are similar, but the Rust compiler might reorder the members to avoid padding. This is where the `#[repr(C)]` attribute comes in. It tells the Rust compiler to skip reordering, and this is necessary when we need the layout to be exactly what we wrote.

### WGSL Layout
Let's see the rules in WGSL. The alignment rule is the same, the maximum alignment of any member. The offset of each member is rounded up to a multiple of *that member's* alignment, and the size of the struct is rounded up to a multiple of the struct's alignment.
```text
struct S with members M1...MN

align(S)  = max(align(M1), ... , align(MN))
offset(M) = roundUp(align(M), offset(prev) + size(prev))
size(S)   = roundUp(align(S), offset(MN) + size(MN))
```

Here is an example:
```wgsl
// o: offset, a: alignment, s: size
struct TestUniform {
    float: f32, // o: 0, a: 4, s: 4
    vector: vec3<f32>, // o: 16, a: 16, s: 12
    time: f32, // o: 28, a: 4, s: 4
    matrix: mat4x4<f32>, // o: 32, a: 16, s: 64
}; // total size = 4 + 12(padding) + 12 + 4 + 64 = 96
```
Based on this, the alignment of the struct above is max(4, 16, 4, 16) = 16, and the size is 96. Let's examine this carefully.

float starts at offset 0 since it is the first member, and it has size 4 and align of 4. Then vector comes, but it has align of 16, so its offset must be a multiple of 16. This means we have 12 bytes of padding just after float. vector has alignment 16 but size 12, so this moves our offset to 28 and then time comes. time has size 4 and align of 4. 28 is a multiple of 4, so we don't need any padding and time can fill the gap. Then comes matrix, which has align of 16, and since 32 is a multiple of 16, matrix can sit at offset 32.

### Matching It in Rust
WGSL adds the padding automatically, Rust doesn't know about it. So we have to add it ourselves.
```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct TestUniform {
    float: f32,
    padding: [f32; 3],
    vector: [f32; 3],
    time: f32,
    matrix: [[f32; 4]; 4],
} // alignment: 4, size: 96
```
Side by side, this is what happens with and without `padding`.
```text
WGSL:              float@0  [pad 4..16]  vector@16  time@28  matrix@32  -> 96
Rust (no padding): float@0  vector@4     time@16    matrix@20           -> 84
```
Without the padding it compiles fine, but vector is not aligned properly, and wgpu throws a runtime error.
```text
In bind group index 0, the buffer bound at binding index 0 is bound with size 84 where the shader expects 96.
```
We got lucky here though. wgpu only catches this because the sizes don't match. If I had put the padding at the end of the struct instead, the size would be 96, the check would pass and the shader would silently read garbage.

### Takeaway
The reason this requires padding is the difference in alignment. The WGSL struct member vec3 has align of 16 and the Rust struct member [f32; 3] has align of 4. WGSL adds padding automatically, but without padding on the Rust side, the bytes do not match. So when writing a uniform struct, I check each member's offset on the WGSL side, and add padding on the Rust side wherever they differ. Placing a vec3 right before a scalar, like vector and time above, lets the scalar fill the gap for free.
"""
