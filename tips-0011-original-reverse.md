**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0011-original-reverse)** 

| [< Example of implementation of a key types change work](./tips-0009-key-types-change) | **Set your own Reverse with custom key types** | [Abbreviated notation for custom key type's definitions >](./tips-0016-custom-key-abbreviation) |

# Set your own Reverse with custom key types
- Normally, the Reverse setting reverses the default scroll direction, but some custom key types may not want to do so.

## Usage
- Set "Reverse" to the scroll extension setting (Scroll) as shown below.
- Only in this case can the normal "Reverse" setting be disabled.
```
|scrollTr=Reverse::1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1|
```
<img src="https://user-images.githubusercontent.com/44026291/215254577-e983e3a7-07b6-4b94-9990-be381d4d3afb.png" width="60%">

### Additial information
- In addition to Reverse, the default (Scroll:`---`) can also be overridden.
```
|scroll9v=---::1,1,-1,-1,-1,-1,-1,1,1/flat::1,1,1,1,1,1,1,1,1$9B_0|
```

- If you want to create your own word/back/mask data with this unique Reverse, you can use variables such as `wordReverse_data`, `backReverse_data`, etc. to distinguish them. You cannot use `wordRev_data` and `backRev_data`.

## Related pages
- [Key types' specification](./keys)
- [Custom key types template](./tips-0004-extrakeys)

| [< Example of implementation of a key types change work](./tips-0009-key-types-change) | **Set your own Reverse with custom key types** | [Abbreviated notation for custom key type's definitions >](./tips-0016-custom-key-abbreviation) |
