# Nabu

> [!note]
> Nabu and its foundational `.xff` specification gurantee the integrity of all data stored.\
> **The data you put in is exactly the data you get out — or you get a clear, predictable error.**

Nabu is a rust library for reading and writing `.xff` files.

<p align="center">
    <img src="pictures/logo_mini.jpeg" alt="Logo made by AI. Edited by me. Because I can't draw for the life of me.">
</p>

The overarching goal of this project is to create a rust library that can be used to build, read and write `.xff` files.
`.xff` is a general purpose file format, with Nabu acting as a serializer and deserializer, as well as an IO abstraction.

The repository contains the `.xff` standard as well as, what I lovingly call, a reference implementation.

This README documents the usage of the most recent version of `.xff`: Version 4.

If you would like to use version 0, 1, 2, or 3, you can refer to the [releases page](https://github.com/Xqhare/nabu/releases/). 

This library is designed for interoperability with [Mawu](https://github.com/Xqhare/mawu), a library for working with `.json` and `.csv` files in rust; Enabling easy data interchange between them.

## License

All files in this repository are doubly licensed under the [MIT License](LICENSE-MIT) and [EPL-2.0 License](LICENSE).
To be clear: You may choose one of the two licenses, or both.

## Contributing

If you would like to contribute to this project, please make sure to read the [Contributing](CONTRIBUTING.md) file.

## Purpose

Nabu was written to satiate my want of being able to embed binary data inside a JSON like data structure.
I also tried to make it easy to detect malformed data, and to make it slightly harder to manipulate the file by hand.

In version 2, I wanted to play with single bits and bit operations.
In version 3, I introduced universal integrity via parity and checksums, and improved performance with index-based parent types.
In version 4, I integrated delta-encoded offset lists, remapped Group 00 markers (offering Hamming Distance of 4 error resilience), naive temporal types, graph parent types, 7-bit ASCII-TEXT, signed NaNs, and structured Nemesis error handling.

## Motivation

After finishing [Mawu](https://github.com/Xqhare/mawu), I wanted to dive deeper into file structures and working with bytes directly, instead of `&str` and later `chars` like in Mawu. Around this time I also had my first deep dive on ASCII after rewatching "The Martian" and thus decided on making my own file format.
I wrote v0 of the `.xff` specification in just a few days, and then started working on the implementation of v0.
After a few weeks of work and running into several issues and design oversights (as expected), I started work on v1.
V1 has morphed the `.xff` specification from a simple, to a more complex format akin to a JSON variation capable of storing arbitrary data in a binary format.
As `xff` is meant to be a jack of all trades, it is important that it can be used in a wide range of use-cases.
Because I like creating problems for myself, the `.xff` specification contains several error detection features. If these are of any use to anyone (or actually work as intended), only time will tell.

## Naming

As with all my projects, Nabu is named after an ancient god.

This library's namesake is the ancient Babylonian god Nabu, the god of literacy, rational arts and scribes.
As the inventor of writing, Nabu is a fitting namesake for a tool designed to create and interpret a new form of written data.

I am still undecided if NABU will also be a recursive acronym.
The only candidate is 'Nabu's Archival Binary Utility' as of now. I don't really like it though.

## Contents

- [Purpose](#purpose)
- [Motivation](#motivation)
- [Naming](#naming)
- [Contents](#contents)
- [Roadmap](#roadmap)
- [Features](#features)
- [`.xff` specification](#xff-specification)
- [Usage](#usage)
    - [Importing](#importing)
    - [A Hello World of sorts](#a-hello-world-of-sorts)
    - [Serde](#serde)
        - [Usage of serde](#usage-of-serde)
    - [`XffValue`](#xffvalue)
        - [From](#from)
        - [Associated Functions](#associated-functions)
        - [Notes on value types](#notes-on-value-types)
            - [Object](#object)
            - [Array](#array)
- [Errors](#errors)
    - [IO Errors](#ioerror)
    - [`InternalError`](#internalerror)
- [Testing](#testing)
    
## Roadmap

`Nabu` uses my [nomos](https://github.com/xqhare/nomos) project management system.

The roadmap for this project can be found in the [nomos.nomos](nomos.nomos) file.

All nomos files follow the syntax defined [here](https://github.com/Xqhare/nomos/blob/master/spec/).

## Features

- Storage of a variety of data types
    - Basic data types
        - Strings, Numbers, Boolean's, Null
        - Naive temporal types (`LocalDate`, `LocalTime`, `LocalDateTime`) and `HpFloat`
    - Arrays, Objects, `OrderedObjects`, Tables, Graphs, Metadata
    - Arbitrary data
- Performant
    - 100MB of complex nested data is deserialized in ~480ms (with raw binary blocks processed at over 2.0 GB/s)
    - Delta-encoded offset lists for parent types
- Strong integrity and resilience
    - CRC-32 checksums and even-parity marker bytes (v3)
    - Remapped Group 00 marker bytes offering Hamming Distance of 4 error resilience (v4)
- Structured error handling
    - Integrated with Nemesis for detailed, context-rich nesting and propagation
- Fully documented
- High test coverage
- Macros

## `.xff` specification
To use Nabu it is not needed to have read the specification, but it is recommended.

All specifications are in the `specifications` directory. 

- [V0](specifications/v0.md).
- [V1](specifications/v1.md).
- [V2](specifications/v2.md).
- [V3](specifications/v3.md).
- [V4](specifications/v4.md).

## Usage

### Importing
Nabu may be imported from GitHub directly:
```toml
[dependencies]
nabu = { git = "https://github.com/Xqhare/nabu" }
```

Please make sure to run `cargo update` to pull the latest version of Nabu from GitHub.

Nabu contains the `serde` module, along with a `XffValue` type, as well as all variants of the `XffValue` type.

A quick overview:
```rust
// All functionality needed to read, parse and write `.xff` files
use nabu::serde::{read, write, remove_file};
// All types needed to store and manipulate entries stored in `.xff` files
use nabu::XffValue;
use nabu::{Array, Object, Data, Number, Metadata};
```

### A Hello World of sorts
While I highly recommend reading the rest of the documentation, here is a example and future quick reference of how to use Nabu, covering all types and the usage of serde:
```rust
use nabu::serde::{read, write, remove_file};
use nabu::XffValue;
use nabu::{Array, Object, Data, Number, Metadata};

let path = "xff-example-data/hello-world.xff";

let mut object: Object = Object::new();

object.insert("String", XffValue::from("Hi mom!"));
object.insert("Number", XffValue::from(usize::MAX));
object.insert("Number", XffValue::from(-42));
object.insert("Number", XffValue::from(42.69));
object.insert("Boolean", XffValue::from(true));
object.insert("Null", XffValue::from(XffValue::Null));

let mut array: Array = Array::new();
array.push(XffValue::from("Hello mom!"));
array.push(XffValue::from(usize::MAX));

object.insert("Array", XffValue::from(array));

object.insert("Data", XffValue::from(Data::from(vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9])));

let mut meta = Metadata::new();
meta.set_creator("Nabu".to_string());
let data = vec![XffValue::Metadata(meta), XffValue::from(object)];

let write = write(path, data);
assert!(write.is_ok());
let read = read(path);
assert!(read.is_ok());
let ok = read.unwrap();
// Returns [Metadata, Body] if head metadata was present
assert!(ok.is_array());
let remove = remove_file(path);
assert!(remove.is_ok());
```

### Serde
`Serde` is a shorthand for serializing and deserializing. 
This module contains all the functions needed for serializing and deserializing `.xff` files, as well as a convenience function for deleting files.

#### Usage of serde
No matter what the extension of the path you provide, it will be converted to ".xff".
For example, if you provide "example.txt", it will be converted to "example.xff".

```rust
# use nabu::serde::remove_file;
use nabu::serde::{read, write};
use nabu::XffValue;
let path = "xff-example-data/serde-example.txt";
let path_2 = "xff-example-data/serde-example.xff";

let data = XffValue::from("hello mom".to_string());

let write = write(path, data.clone());
assert!(write.is_ok());
let read = read(path_2);
assert!(read.is_ok());
let ok = read.unwrap();
assert_eq!(ok, data);
# remove_file(path_2).unwrap();
```

### `XffValue`
A `XffValue` is the type used by Nabu to store and manipulate data.
There are basic types such as `String`, `Number`, `Boolean`, `Null` and `Data`, along with the `Array`, `Object`, `Table` and `Metadata` types.

An `Array` is a list of `XffValue`s, and an `Object` is a list of key-value pairs of `String`s and `XffValue`s.

```rust
use nabu::{Data, Number, XffValue};
let data = XffValue::from("hello mom".to_string());
let data_2 = XffValue::Number(Number::from(-42));
let data_4 = XffValue::Data(Data::from(vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9]));
```

The types are explained along with the `XffValue` enum, instead of in their own chapters, as I found it easier to understand.

#### From

There are many implementations of the `From` trait for the `XffValue` enum, this is a comprehensive list:

- `XffValue::from()`
    - `&str`, `String`, `&String`, `char` -> `XffValue::String`
    - `usize`, `u8`, `u16`, `u32`, `u64` -> `XffValue::Number`
    - `isize`, `i8`, `i16`, `i32`, `i64` -> `XffValue::Number`
    - `f32`, `f64` -> `XffValue::Number`
    - `Number` -> `XffValue::Number`
    - `bool` -> `XffValue::Boolean`
    - `Data` -> `XffValue::Data`
    - `Vec<V>` where `V` can be converted to `XffValue` -> `XffValue::Array`
    - `Array` -> `XffValue::Array`
    - `HashMap<S, V>`, `BTreeMap<S, V>` or `Vec<(S, V)>` where `S` can be converted to `String` and `V` to `XffValue` -> `XffValue::Object`
    - `Object` -> `XffValue::Object`
    - `Metadata` -> `XffValue::Metadata`
    - `Table` -> `XffValue::Table`

Along with a comprehensive example:
```rust
use nabu::{XffValue, Data, Number};

let string_0 = XffValue::from("hello mom");
let string_1 = XffValue::from("hello mom".to_string());

let number_0 = XffValue::from(42);
let number_1 = XffValue::from(-42);
let number_2 = XffValue::from(42.2);
let number_3 = XffValue::from(-42.2);
let number_4 = XffValue::from(f64::MAX);
let number_5 = XffValue::from(usize::MAX);
let number_6 = XffValue::from(isize::MAX);
let number_7 = XffValue::from(u8::MAX);
let number_8 = XffValue::from(i8::MAX);

let data_0 = XffValue::from(vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);
let data_1 = XffValue::from(vec![152, 142, 202, 33, 54, 5, 86, 197, 38, 209]);


let number_9 = XffValue::Number(Number::from(-42));
let number_10 = XffValue::Number(Number::from(42));
let number_11 = XffValue::Number(Number::from(42.2));
let number_12 = XffValue::Number(Number::from(-42.2));
let number_13 = XffValue::Number(Number::from(f64::MAX));
let number_14 = XffValue::Number(Number::from(usize::MAX));
let number_15 = XffValue::Number(Number::from(isize::MAX));
let number_16 = XffValue::Number(Number::from(u8::MAX));
let number_17 = XffValue::Number(Number::from(i8::MAX));

let data_2 = XffValue::Data(Data::from(vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9]));
let data_3 = XffValue::Data(Data::from(vec![152, 142, 202, 33, 54, 5, 86, 197, 38, 209]));


let string_2 = XffValue::from("hello mom".to_string());

let number_18 = XffValue::Number(Number::Unsigned(42));
let number_19 = XffValue::Number(Number::Integer(-42));
let number_20 = XffValue::Number(Number::Float(42.2));

```

There are also several implementations of the `From` trait for the different types:

- `Number`
    - `usize`, `u8`, `u16`, `u32`, `u64` -> `Number::Unsigned`
    - `isize`, `i8`, `i16`, `i32`, `i64` -> `Number::Integer`
    - `f32`, `f64` -> `Number::Float`

- `Data`
    - `Vec<D>` where `D` can be converted to `u8` -> `Data`

- `Array`
    - `Vec<V>` where `V` can be converted to `XffValue` -> `Array`

- `Object`
    - `HashMap<S, V>`, `BTreeMap<S, V>` or `Vec<(S, V)>` where `S` can be converted to `String` and `V` to `XffValue` -> `Object`

#### Macros

Two macros are made available:

1. `xff!()`
    - Creates a new `XffValue` from any supported type
    - Convenience for `XffValue::from()`
2. `tvec_to_xff_value!(Vec<T>)`
    - Converts a vector of any type `T` to a `XffValue::Array` filled with `XffValue` derived from `T`

#### Associated Functions

`XffValue` has several associated functions:
- `into_{type}`
    - Returns an option if the value is of the requested type.
- `is_{type}`
    - Returns a bool if the value is of the requested type.
- `is_true`, `is_false` and `is_null`
    - Return true if the assertion is true

A quick example using `Number`, but it is applicable to any type:
```rust
use nabu::{XffValue, Number};

let number = XffValue::Number(Number::from(42));

assert!(number.is_number());
assert!(!number.is_string());

let inner_number = number.into_number().unwrap();
assert_eq!(inner_number, Number::from(42));
let inner_value_wrong_type = number.into_data();
assert_eq!(inner_value_wrong_type, None);
```

`Number` has the associated functions:

- `into_usize`, `into_isize`, `into_f64`
- `is_unsigned`, `is_integer`, `is_float`
- `as_string` -> This converts any number into a string
- `as_u8()` -> converts the number into an ASCII encoded byte-stream

`Object` has the associated functions:

- `new` -> creates a new empty `Object`
- `into_btree_map`, `into_hash_map` -> converts the object into a `BTreeMap` or `HashMap`

The underlying data can be interacted with directly by using:

- `is_empty`
- `clear`
- `insert`
- `remove`
- `get`
- `contains_key`
- `iter`
- `len`

`Array` has the associated functions:

- `new` -> creates a new empty `Array`
- `into_vec` -> converts the array into a `Vec`

The underlying data can be interacted with directly by using:

- `is_empty`
- `clear`
- `push`
- `pop`
- `get`
- `contains`
- `iter`
- `len`
- `insert`
- `remove`

`Data` has the associated functions:

- `is_empty`
- `clear`
- `len`
- `into_vec`

##### Notes on value types
All types are printable.
The default returned by `XffValue::default()` is `XffValue::Null`.

###### `Object`
Any `Object` can be indexed with strings. This returns a reference by key.
```rust
use nabu::{Object, XffValue};

let mut object = Object::new();

object.insert("Key", "hello mom");
object.insert("Key2", -42);

let value = &object["Key"];
assert_eq!(value, &XffValue::from("hello mom"));

let value2 = &object["Key2"];
assert_eq!(value2, &XffValue::from(-42));
```

###### `Array`
Any `Array` can be indexed with integers. This returns a reference by index.
```rust
use nabu::{Array, XffValue};

let mut array = Array::new();

array.push("hello mom");

let value = &array[0];
assert_eq!(value, &XffValue::from("hello mom"));
```

### Errors

Nabu returns `nemesis::NemesisError` for error handling, which integrates structural error nesting, source tagging, and context propagation.

#### Printing Errors

A `NemesisError` prints the entire causal error chain along with source labels and contexts.

```rust
if let Err(err) = nabu::serde::read("data.xff") {
    // Prints formatted nested error hierarchy
    eprintln!("{}", err);
}
```

#### Downcasting to Leaf Errors

You can downcast the leaf error to investigate the root cause (such as a specific `NabuError` variant or a standard `std::io::Error`):

```rust
use std::io;
use nabu::error::NabuError;

if let Err(err) = nabu::serde::read("data.xff") {
    if let Some(io_err) = err.downcast_ref::<io::Error>() {
        eprintln!("IO issue: {}", io_err);
    } else if let Some(nabu_err) = err.downcast_ref::<NabuError>() {
        match nabu_err {
            NabuError::EmptyXFF => eprintln!("Empty XFF file"),
            _ => eprintln!("Parsing error: {}", nabu_err),
        }
    }
}
```

### Testing
Nabu can be tested with the following commands:
```bash
cargo test
```

Or:
```bash
cargo test --all-features -- --include-ignored
```

> [!note]
> Ignored tests require the `--all-features` flag as some are feature dependent.

### Performance (v4)

Version 4 of the XFF specification introduces substantial performance enhancements in serialization and deserialization, achieving optimized zero-allocation patterns and hardware-accelerated integrity verification.

#### Key Optimizations
1. **Zero-Allocation Serializer**: All serialization writes directly to a mutable reference buffer (`&mut Vec<u8>`). For parent collections, elements are cached and written via temporary local stack arrays to avoid nested heap allocations.
2. **Fast LEB128 Skip Scanning**: Deserializing indices skips delta offsets by checking the continuation bit directly (detecting bytes `< 0x80`), avoiding math and decoding overhead during sequential parsing.
3. **CRC-32 Hardware Acceleration**: Leverages a compile-time lookup table (`const fn`) and the *Slice-by-8* algorithm in `athena` to parallelize checksum computation.
4. **ASCII String Optimization**: Constructs string outputs directly from character streams to eliminate intermediate byte vector allocations.

#### Benchmarks

Benchmark cases run on a representative dataset in release mode (measured in time per operation and throughput):

| Benchmark Case | Mode | Time/Op | Throughput | Description |
| :--- | :---: | :---: | :---: | :--- |
| **primitives** | Ser | 328.8 ns | N/A | Null, Booleans, NaN |
| **primitives** | Deser | 223.4 ns | N/A | Null, Booleans, NaN |
| **`large_array`** | Ser | 27.8 µs | 306.87 MB/s | Array of 1000 integers |
| **`large_array`** | Deser | 20.1 µs | 424.97 MB/s | Array of 1000 integers |
| **`large_data` (1 MB)** | Ser | 1.2 ms | 847.30 MB/s | Raw binary blob |
| **`large_data` (1 MB)** | Deser | 490.7 µs | 2037.87 MB/s | Bounded by Slice-by-8 CRC32 |
| **`complex_payload`** | Ser | 381.0 µs | 183.99 MB/s | 4-level nested config document |
| **`complex_payload`** | Deser | 337.9 µs | 207.49 MB/s | 4-level nested config document |

- **Raw payload deserialization** hits the hardware computation ceiling at **2.04 GB/s**.
- **Complex object serialization** is optimized for low-allocation, high-density structures, processing deeply nested configuration payload graphs at **180+ MB/s**.
