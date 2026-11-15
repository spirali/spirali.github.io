+++
title = "Test: comparing code formatting"
date = 2026-10-19
path = "blog/test_compare"

[extra]
my_draft = true
+++

This is an artificial post demonstrating the `compare` shortcode. Two snippets are shown side by side, each with its own syntax highlighting.

## Default width

The snippets are separated by a line containing only `===`.

{% <compare left="Dense" right="Spread out"> %}
```rust
fn area(w:u32,h:u32)->u32{if w==0||h==0{return 0;}w*h}
```
===
```rust
fn area(w: u32, h: u32) -> u32 {
    if w == 0 || h == 0 {
        return 0;
    }
    w * h
}
```
{% </compare> %}

Longer lines scroll horizontally inside their own column:

{% <compare left="One line" right="Wrapped"> %}
```rust
let total = items.iter().filter(|i| i.active && i.price > 0).map(|i| i.price * i.count).sum::<u64>();
```
===
```rust
let total = items
    .iter()
    .filter(|i| i.active && i.price > 0)
    .map(|i| i.price * i.count)
    .sum::<u64>();
```
{% </compare> %}

With `max_width={40}` a ruler is drawn at column 40 and everything past it is tinted:

{% <compare left="One line" right="Wrapped" max_width={40}> %}
```rust
let total = items.iter().filter(|i| i.active && i.price > 0).map(|i| i.price * i.count).sum::<u64>();
```
===
```rust
let total = items
    .iter()
    .filter(|i| i.active && i.price > 0)
    .map(|i| i.price * i.count)
    .sum::<u64>();
```
{% </compare> %}

## Single column

The `code_tab` shortcode gives one snippet the same labelled look:

{% <code_tab label="main.rs"> %}
```rust
fn main() {
    println!("Hello!");
}
```
{% </code_tab> %}

It takes `max_width` too:

{% <code_tab label="main.rs" max_width={30}> %}
```rust
fn main() {
    println!("Hello, this line is too long!");
}
```
{% </code_tab> %}

## Wide variant

With `wide=true` the block breaks out of the text column (on narrow screens it stacks vertically).

{% <compare left="Python, before" right="Python, after" wide={true}> %}
```python
def process(data, verbose = False, retries=3):
    result = [ x*2 for x in data if x>0 ]
    if verbose: print("done", len(result))
    return result
```
===
```python
def process(data, verbose=False, retries=3):
    result = [x * 2 for x in data if x > 0]
    if verbose:
        print("done", len(result))
    return result
```
{% </compare> %}
