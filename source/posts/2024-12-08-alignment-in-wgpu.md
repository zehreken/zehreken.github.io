layout = "post"
title = "[DRAFT] Alignment in WGPU"
created = "2024-12-08"
updated = "2026-11-30"
tags = "#wgpu #rust #c++"
markdown = """
I've been hitting my head against the wall, trying to understand alignment in wgpu uniforms. This post is basically my notes and tests about on wgpu alignment. I thought it might prove useful for others as well.

I used [this page](https://www.w3.org/TR/WGSL/#alignment-and-size) a lot, it has a lot of useful information. Instant surprise, `bool` in WGSL is 4 bytes. But then it does not really matter in this context since you cannot use it in a uniform.

For example the shader below will throw an error at runtime complaining that the type is not host-shareable. It does not mention which type though.
```wgsl
struct WrongUniform {
    flag: bool
}

@group(0) @binding(0)
var<uniform> wrong_uniform: WrongUniform;
```

Rust alignment and WGSL alignment do not match. I didn't know this and it was driving me crazy. Let's remember Rust and C++ alignment first.
Rust, similar to C++ has two rules for size and alignment. Alignment of a struct is the maximum alignment of any member, and size is rounded up to a multiple of that alignment, so array elements stay aligned.

```rust
struct A {
    a: u8,
    b: u32,
    c: u8,
}
```
```cpp
struct A {
    uint8_t a;
    uint32_t b;
    uint8_t c;
};
```

The C++ struct above has alignment of 4 since uint32_t is 4 bytes and size of 12. The Rust struct above has alignment of 4 since u32 is 4 bytes but size is 8. I said that Rust and C++ are similar but Rust compiler might reorder the members to avoid padding. This is where #[repr(C)] attribute comes in. It tells the Rust compiler to skip reordering. And this is necessary when we want the Rust struct layout as we designed.

In WGSL the rule for alignment is similar which is maximum alignment of any member or
```
struct S with members M1...MN
max(AlignOfMember(S, 1), ... , AlignOfMember(S, N))
```
o: offset, a: alignment, s: size
// wgsl code
```wgsl
struct Uniforms {
    float_a: f32, // o: 0, a: 4, s: 4
    vec3_a: vec3<f32>, // o: 16, a: 16, s: 12
    time: f32, // o: 28, a: 4, s: 4
    mat44_a: mat4x4<f32>, // o: 32, a: 16, s: 64
}; // total size = 4 + 12(padding) + 12 + 4 + 64 = 96
```
Based on this alignment of the struct above is max(4, 16, 4, 16) = 16. And the size is 96. Let's examine this carefully.
float_a starts at offset 0 since it is the first member and it is size 4 and align of 4. Then vec3_a comes but it has align of 16, so the offset must be a multiple of the alignment, that is 16. This means we have 12 bytes padding just after float_a. vec3_a has alignment 16 but size 12, so this moves our offset to 28 and then time comes. time has size 4 and align of 4. 28 is a multiple of 4 so we don't need any padding and time can fill the gap. then comes mat44_a, which has align of 16 and since 32 is a multiple of 16, mat44_a can sit at offset 32.

for struct S
rule for offset = roundUp(align(S), prev_offset + prev_size)
rule for size = roundUp(AlignOf(S), justPastLastMember)

// rust code
```rust
#[repr(C)]
#[derive(Debug, Copy, Clone, bytemuck::Pod, bytemuck::Zeroable)]
struct TestUniform {
    float_a: f32,
    vec3_a: [f32; 3], // padding
    vec3_b: [f32; 3],
    times: f32,
    mat44: [[f32; 4]; 4],
} // alignment: 4, size: 96
```
without vec3_a(padding), it compiles fine but vec3_b is not aligned properly, and wgpu throws a runtime error.
```
In bind group index 0, the buffer bound at binding index 0 is bound with size 84 where the shader expects 96.
```
Without the padding the Rust struct size is now 84 bytes but the shader expects 96.

The reason this requires padding is the difference in alignment. WGSL struct member vec3 has align of 16 and Rust struct member [f32; 3] has align of 4. WGSL adds padding automatically but without padding on Rust side, bytes do not match.
"""