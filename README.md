<div align="center">
	<img src="https://github.com/148x/148x/blob/main/ayor_banner_large.png?raw=true" />
	<h4>"i dip my toe everywhere"</h4>
	<h6><i>sudo apt install opsec</i></h6>
</div>

<hr />

Hey! I'm <a href="https://github.com/148x">ayor</a> fucking around & figuring out low-level systems, reverse engineering, llms, and open-source tools.

<br />

### <img align="right" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQM0hEdpBoN3MasZwVXlYTXtrG7P43tkzaakVDLRMw2Lw&s=10" width="480" />
```bash
$ uname -a
Linux arch 6.12 x86_64 GNU/Linux

$ rustc - -o /tmp/a && /tmp/a <<'EOF'
use std::ptr::null;
#[repr(C)] union U { a: *const (), b: [u8; 8] }
fn main() {
    let x = unsafe { U { a: null::<()>() }.b };
    let y = x.iter().fold(0usize, |acc, &v| acc.rotate_left(7) ^ (v as usize));
    println!("{}", if y == 0 { "still works" } else { "bro" });
}
EOF
