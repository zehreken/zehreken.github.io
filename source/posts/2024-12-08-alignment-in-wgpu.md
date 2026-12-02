layout = "post"
title = "[DRAFT] Alignment in WGPU"
created = "2024-12-08"
updated = "2026-11-30"
tags = "#wgpu #rust #c++ #winit"
markdown = """
I've been hitting my head to the wall while trying to understand alignment in wgpu. I wanted to add some working and non-working examples so that I can understand it better. 

First of all [this page](https://www.w3.org/TR/WGSL/#alignment-and-size) has a lot of useful information. Instant surprise, `bool` in wgsl is 4 bytes. But then it does not really matter since you cannot use it in a uniform.

So the shader below won't compile.
```wgsl
struct Uniform {
    bool_1: bool
}

@group(0) @binding(0)
var<uniform> uniforms: Uniforms;
```

The most important thing to learn from this post is that Rust alignment and WGSL alignment do not match. I didn't know this and it was driving me crazy. Let's remember Rust alignment first.
Rust, similar to C++ has two rules for size and alignment. Alignment of a struct is the maximum alignment of any member, and size is rounded up to a multiple of that alignment, so arrray elements stay aligned.

```rust
struct A { a: u8, b: u32, c: u8 }
```
```cpp
struct A { uint8_t a; uint32_t b; uint32_t c };
```

The C++ struct above has alignment of 4 since uint32_t is 4 bytes and size of 12. The Rust struct above has alignment of 4 since u32 is 4 bytes but size is 8. I said that Rust and C++ is similar but Rust compiler reorders the members to avoid padding. This is where #[repr(C)] attribute comes in. It tells the Rust compiler to skip reordering. And this is necessary when we want to Rust struct match another struct in a different language. 

o: offset
a: alignment
s: size
// wgsl code
```wgsl
struct Uniforms {
    float_a: f32, // o: 0, a: 4, s: 4
    vec3_a: vec3<f32>, // o: 16, a: 16, s: 12
    float_b: f32, // o: 32, a: 4, s: 4
    mat44: mat4x4<f32>, // o: 16, a: 16, s: 64
}; // total size = 4 + 12(padding) + 12 + 4(padding) + 4 + 12(padding) + 64 = 112
```

// rust code
```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct TestUniform {
    float_a: f32,
    vec3_a: [f32; 3],
    vec3_b: [f32; 3],
    float_b: f32,
    mat44: [[f32; 4]; 4],
}
```
without pad_1, it compiles fine but vec3_1 is aligned properly, so the value on wgsl side is bogus

Since 112 is a multiple of 16, no additional padding is required at the end of the struct.
Imagine this struct, alignment is determined by the largest alignment required for any of the fields.
some words to explain
stride:
"""