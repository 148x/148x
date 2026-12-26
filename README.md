<div align="center">
	<img src="https://github.com/148x/148x/blob/main/ayor_banner_large.png?raw=true" />
	<h4>"i dip my toe everywhere"</h4>
	<h6>~ <i>sudo apt install opsec</i> ~</h6>
	<h6>~ <i>I really use arch btw</i> ~</h6>

</div>

<hr />

Hey! I'm <a href="https://github.com/148x">ayor</a>. fucking around w/low-level systems, reverse engineering, llms, and open-source tools.

<br />

### <img align="right" src="https://i.ytimg.com/vi/_h038UvLsFg/maxresdefault.jpg" width="480" height="360" />
```rust
#![no_std]
#![allow(dead_code, unused_unsafe)]

#[repr(C, packed)]
struct Ayor {
    commissions: bool,
}

impl Ayor {
    const unsafe fn init() -> Self {
        Self { commissions: false }
    }

    #[inline(always)]
    unsafe fn greet(&self) -> ! {
        let _ptr: *const u8 = core::mem::transmute(self);
        panic!("segfaulting with style");
    }
}
