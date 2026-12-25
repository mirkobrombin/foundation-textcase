# textcase

Names in every way of writing them, for Foundation programs.

- `Snake` writes `my_long_name`, `Shout` writes `MY_LONG_NAME` and `Kebab` writes `my-long-name`.
- `Camel` writes `myLongName` and `Pascal` writes `MyLongName`.
- `Title` writes `My Long Name`, `Sentence` writes `My long name` and `Train` writes `My-Long-Name`.
- `Words` only cuts a name into its words.

Any of these forms can be the source. `HTTPServer` is cut into `HTTP` and `Server`, and digits stay with the word
before them, as in `utf8String`. Letters of all alphabets change their case.

## Use

```
dependency textcase ^0.1.0 registry foundation
```

```foundation
import textcase

fn columnOf(field String) String {
    textcase.Snake(field)
}
```

## License

MIT OR Apache-2.0.
