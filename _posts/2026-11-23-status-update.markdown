---
layout: post
title:  "Status update #2"
author: Sarah Harris
date: 2026-11-23
---

We're currently working toward supporting CHERIoT compartments in Rust.
Our prototype implementation can be seen [here](https://github.com/CHERIoT-Platform/cheri-rust/pull/282).
It provides direct control of compartments from Rust code, with Cargo integration to be added once we're happy everything works well.

The prototype changes haven't been merged yet because we think there may still be ways to improve the design.
Our thoughts on the next iteration are explained in [this RFC](TODO).

# Compartments
Compartments separate different parts of a firmware image, and prevent unauthorised code and data access between them.
They are a core feature of CHERIoT, built using hardware security features and the architecture of the RTOS.
They're useful if, for example, you would prefer that third party dependencies not be able to see your cryptographic keys, or if you want to guarantee that a bad memory access in some unrelated code can't touch your network stack.

TODO: check layout for this.
![Diagram of a system divided into multiple compartments, preventing security issues at the compartment boundaries](images/compartment.svg)

They do this by limiting communication between compartments to specific designated functions, which are chosen by the programmer, and enforced by the hardware and RTOS.
Calls within compartments work as usual.

# Crates
The Rust ecosystem divides larger pieces of software into “crates”.
Crates are roughly the same level of division as libraries in other languages, and are the normal unit of code distributed and reused via package management.

We think it makes sense to divide compartments and crates on the same lines.
In our current iteration of compartments in Rust, the compartment to code belongs is controlled at the crate level.
Public functions automatically become compartment entry points which can be called from other compartments.
Functions imported via `extern` blocks must be annotated to say which compartment they came from, or they will be assumed to come from the declaring compartment.

# Syntax

An example program (taken from `cheri/examples/cheri_compartment_attr/`) looks like this:

`log/src/lib.rs`
```Rust
#![no_std]
#![feature(cheriot_attributes)]
#![cheri_compartment = "log4rust"]

use cheriot::*;

pub fn record(key: &str, value: &str) {
    println!("[log] {key} -> {value}");
}
```

`my_app/src/lib.rs`
```Rust
#![no_std]
#![feature(cheriot_attributes)]
#![cheri_compartment = "my_app"]

#[unsafe(export_name = "_Z9call_rustv")]
pub fn call_rust() -> core::ffi::c_int {
    log::record("hello", "from rust");
    core::ffi::c_int::from(0)
}
```

The `my_app` crate contains the function which is run to launch the firmware, and exists in its own compartment.
It calls into the `log` compartment.
The compartment boundary keeps the two isolated from each other, and prevents any bad behaviour in the logging compartment affecting the rest of the application.

`#![feature(cheriot_attributes)]` is needed in both crates to enable the CHERIoT features we need.

The attribute `#[cheri_compartment = "..."]` then sets the compartment name for each crate.
The `my_app` crate lives in a compartment called `my_app`, the `log` crate in the `log4rust` compartment.

`call_rust()` is called from C++ startup code, so [`export_name`](https://doc.rust-lang.org/reference/abi.html#the-export_name-attribute) is used to give it a symbol name compatible with C++ name mangling.
It is also a public function, so it automatically becomes an entry point to the compartment, as does `record()` in the `log` crate.

The call into `log` from `my_app` doesn't need any special care as the compiler already has enough information to know that it's a cross-compartment call.

If using XMake, which most projects will, the build system needs to be told what compartments the project contains to allow it to link them correctly.

Functions can also be imported from non-Rust compartments, in which case the originating compartment must be specified.
For example, to import the initialisation call for the system network stack:
```Rust
#[cheri_compartment = "TCPIP"]
unsafe extern "C" {
    pub fn network_start();
}
```

# Limitations
With the current design, some care is needed to ensure compartment names are consistent across crates, and name mangling must be handled by the programmer.
We also don't currently provide a way to control interrupt state for compartment entry points.

Functions using templating can't be exported across compartments because of the way templating works, and we don't expect to support this in the foreseeable future due to the complexity of making it work safely.

CHERIoT provides shared libraries, which can be imported and written in Rust using `extern "cheriot-library-call"`, but aren't currently handled automatically.

# Implementation Details
Our changes for this prototype add the new attributes, validate them, and use them to generate appropriate instructions for LLVM.

The validation code checks, for example, that crates are only given one compartment, and that only values eligible to be used across compartments are imported and exported.
Globals, constants, and templated functions can't currently be exported from Rust.

Compartment ownership is then automatically applied to public functions in compartment crates, along with functions in annotated `extern` blocks.
At each function call, the compiler compares the compartment of the calling and called functions, and decides which type of call needs to be generated.
Functions being called from the same compartment use the normal Rust calling convention.
Calls across compartments use the secure cross-compartment calling convention.

LLVM and the build system then use that information to generate the machinery that makes compartments work (import and export tables, and make cross compartment calls using the RTOS' switcher).
For details of the calling convention, see [the programmer's guide](https://cheriot.org/book/compartments.html) and [the specification](https://github.com/CHERIoT-Platform/cheriot-sail/releases/download/v1.0/cheriot-architecture-v1.0.pdf).

# Future Plans
We've posted a [new RFC](TODO) with details of our next iteration of compartment support in Rust.
Comments and suggestions welcome!

The summary is: we're exploring controlling compartments via the `#[crate_type = "..."]` and `#[crate_name = "..."]` attributes.
This would then allow them to be defined by build systems, including Cargo, which would give us ways to make the feature easier to use.
