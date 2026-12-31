# mac

```js
// usage
chance.mac()
chance.mac({delimiter: '-'})
```

Return a random MAC Address (EUI-48).

```js
chance.mac()
=> '08:c2:88:ad:49:23'
```

Optionally specify a specific delimiter between octets.

```js
chance.mac({delimiter: '-'})
=> '00-0d-b9-52-f2-f0'
```


Both `mac()` and `mac_address()` default to 48 bits. Set `bits: 64` to
generate eight random octets (EUI-64 format). Other sizes raise a RangeError.
These values are for test data and may include reserved addresses.

```js
chance.mac({bits: 64, delimiter: '-'})
=> '08-c2-88-ad-49-23-6b-70'

chance.mac_address({bits: 64, separator: ':'})
=> '08:C2:88:AD:49:23:6B:70'

chance.mac_address({bits: 64, networkVersion: true})
=> '08C2.88AD.4923.6B70'
```
