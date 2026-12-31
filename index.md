# MsgPack Converter

Markdown version of <https://ref45638.github.io/msgpack-converter/>. The interactive converter itself is only on the HTML page.

By [ref45638](https://github.com/ref45638) · First published May 6, 2022 (2022-05-06) · Last updated December 30, 2026 (2026-12-30)

## Decode MessagePack to JSON and encode JSON to MessagePack online

MsgPack Converter is a free, open-source online tool that decodes MessagePack (MsgPack) data into readable JSON and encodes JSON back into MessagePack. It reads and writes the binary payload in three text formats: Base64, hexadecimal and Go `[]byte` literals. Every conversion runs locally in your browser, so the data you paste is never uploaded.

Choose the format of a payload copied from a log line, a cache entry, a network capture or a debugger, paste it into the MsgPack panel and press Decode. To go the other way, write JSON in the JSON panel and press Encode. There is nothing to install and no account to create.

## What is MessagePack?

[MessagePack](https://msgpack.org/) is a binary serialization format. It carries the same kinds of values as JSON (maps, arrays, strings, numbers, booleans and null) and adds raw binary data and extension types such as timestamps, but it stores them as compact bytes instead of text.

The format saves space by packing a value's type and length into a single prefix byte whenever it can. According to the [MessagePack specification](https://github.com/msgpack/msgpack/blob/master/spec.md), integers from 0 to 127 take one byte, a string of up to 31 bytes needs one extra byte, and a map or array with up to 15 items has a one-byte header. The JSON text `{"compact":true,"schema":0}` therefore shrinks from 27 bytes to 18 bytes, which is 33% smaller.

Because the result is binary, it cannot be read in a log file or a terminal. Programs usually print it as Base64, as hex or as a byte array, and those are the forms this converter accepts.

## Supported formats: Base64, Hex and Go []byte

The three buttons at the top of the MsgPack panel select how the MessagePack bytes are written. The same format is used for the input when you decode and for the output when you encode. Every example below is the same four bytes, the MessagePack encoding of `{"a":1}`.

### Base64 strings

Standard Base64 text, for example `gaFhAQ==`. Spaces and line breaks inside the text are ignored and the trailing `=` padding is optional. The URL-safe alphabet that uses `-` and `_` is not supported.

### Hex strings

Hexadecimal byte pairs, for example `81 a1 61 01`. Spaces, commas, line breaks and `0x` prefixes are ignored, so `81a16101` and `0x81, 0xa1, 0x61, 0x01` are read the same way. Encoded output is written as lowercase pairs separated by spaces.

### Go []byte values

A Go byte slice literal, for example `[]byte{0x81, 0xa1, 0x61, 0x01}`. Plain lists in braces or square brackets are accepted as well, with each value written in decimal from 0 to 255 or in hex with a `0x` prefix. The text that Go prints for `fmt.Println(data)`, such as `[129 161 97 1]`, can therefore be pasted directly.

## How to decode MsgPack to JSON

1. Select the format of your data with the **Base64**, **Hex** or **[]byte** button.
2. Paste the MessagePack data into the MsgPack panel.
3. Press **Decode**, or press Ctrl+Enter (⌘+Enter on macOS) while the cursor is in the MsgPack panel.
4. Read the JSON in the JSON panel. It is indented with two spaces, and **Copy** puts it on the clipboard.

If the input cannot be read, a short error message appears at the bottom of the MsgPack panel. Typical causes are a hex string with an odd number of digits, a byte value above 255, or MessagePack data that is cut off before its end. Select the format before you paste: if the JSON panel already holds a value, switching format re-encodes that value and replaces what is in the MsgPack panel.

## How to encode JSON to MsgPack

1. Type or paste valid JSON into the JSON panel.
2. Select the output format: **Base64**, **Hex** or **[]byte**.
3. Press **Encode**, or press Ctrl+Enter while the cursor is in the JSON panel.
4. Copy the MessagePack from the MsgPack panel.

Whenever the JSON panel contains JSON, choosing a different format button encodes it again and replaces the contents of the MsgPack panel, so you can get one value as Base64, as hex and as a Go byte slice without retyping it. Whole numbers up to 9,007,199,254,740,991 in either direction are written in the smallest MessagePack integer type that fits; larger numbers and numbers with a fraction are written as 64-bit floats.

## Example: one value in every format

The JSON object below is 27 bytes of text. As MessagePack it is 18 bytes: 1 byte for the two-entry map, 8 for the key `compact`, 1 for `true`, 7 for the key `schema` and 1 for the integer 0. To get the JSON back, select a format, paste the matching row into the MsgPack panel and press Decode.

| Format    | Value |
| --------- | ----- |
| JSON      | `{"compact":true,"schema":0}` |
| Base64    | `gqdjb21wYWN0w6ZzY2hlbWEA` |
| Hex       | `82 a7 63 6f 6d 70 61 63 74 c3 a6 73 63 68 65 6d 61 00` |
| Go []byte | `[]byte{0x82, 0xa7, 0x63, 0x6f, 0x6d, 0x70, 0x61, 0x63, 0x74, 0xc3, 0xa6, 0x73, 0x63, 0x68, 0x65, 0x6d, 0x61, 0x00}` |

## Frequently asked questions

### What is MessagePack (MsgPack)?

MessagePack, often shortened to MsgPack, is a binary serialization format. It holds the same kind of structured data as JSON but encodes it as compact bytes instead of text, so messages are smaller.

### How do I decode MsgPack Base64 to JSON?

Select Base64, paste the MsgPack data into the MsgPack panel and press Decode. The JSON result appears in the JSON panel.

### Is MsgPack Converter free to use?

Yes. MsgPack Converter is free and open source under the MIT License, and the source code is on GitHub.

### Is my data uploaded to a server?

No. Decoding and encoding are done by JavaScript in your browser, and the converter never sends the contents of either panel anywhere. The [privacy page](https://ref45638.github.io/msgpack-converter/privacy/) lists the third-party services that the site loads.

### Can I paste a Go byte slice printed with fmt.Println?

Yes. Select []byte and paste it as printed, for example [129 161 97 1]. Decimal values, 0x hex values and the []byte{...} literal syntax are all accepted.

### Why is MessagePack smaller than JSON?

MessagePack does not need the quotes, colons, commas and brackets that JSON uses as text. It writes a short type and length prefix instead (one byte for small values), and small integers, true, false and null each take a single byte.

### How are binary and timestamp values shown?

JSON has no type for them. A MessagePack binary value is shown as an object that lists its bytes by index, and a timestamp is shown as an ISO 8601 date string. Integers above 9,007,199,254,740,991 lose precision because they are read as JavaScript numbers.

### Which library does the converter use?

It uses the [@msgpack/msgpack](https://github.com/msgpack/msgpack-javascript) library, the JavaScript implementation published by the MessagePack organization, loaded from the jsDelivr CDN.

## About this tool

MsgPack Converter is maintained by ref45638 and has been online since May 2022. Hex support was added in January 2026, and the current version, 2.0, uses a split-view layout that was introduced in February 2026. The page is plain HTML, CSS and JavaScript with no build step, and it is hosted on GitHub Pages.

- [About MsgPack Converter](https://ref45638.github.io/msgpack-converter/about/): who maintains it and how it has changed
- [Privacy](https://ref45638.github.io/msgpack-converter/privacy/): what happens to the data you paste and which third-party services load
- [Contact](https://ref45638.github.io/msgpack-converter/about/#contact): report a bug or ask a question
- [Corrections](https://ref45638.github.io/msgpack-converter/about/#corrections): report a mistake in this guide
- [Source code on GitHub](https://github.com/ref45638/msgpack-converter), released under the MIT License
