# VirtualConsole

erars have internal `VirtualConsole` state to handle print, delete, reuselines

## ConsoleSerde

Normally, you'll face this type from erars family.

```rust
pub struct ConsoleSerde<'a> {
    pub rebuild: bool,
    pub bg_color: Color,
    pub hl_color: Color,
    #[serde(skip_serializing_if = "ConsoleLine::is_empty")]
    pub last_line: &'a ConsoleLine,
    pub lines: Vec<ConsoleLine>,
}
```

`last_line` is lastest line of `VirtualConsole` you should treat this as temporary value because it can easily modified without notice.

`rebuild` shows whether you should keep previous lines or not. This is because there are some command which invalidate such state(e.g. CLEARLINE).

If `rebuild` is `true` erars will return *all* lines which can be displayed. Or `rebuild` is `false` erars just return other lines incrementally.