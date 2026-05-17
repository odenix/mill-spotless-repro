# Spotless RelPathRef ReadWriter Bug Repro

This is the best end-to-end repro I could come up with.
This is not how I discovered this bug; I discovered it
while working on a Mill fork that implements a Pkl frontend PoC.

The `.spotless-formats.json` setup follows the official Spotless example:
https://mill-build.org/mill/javalib/linting.html

## Symptom

1. run `./mill spotless --check` once
2. verify cache was written: `stat -c %y out/spotlessFormats.json`
3. run `./mill spotless --check` again
4. verify cache was rewritten (different timestamp): `stat -c %y out/spotlessFormats.json`

When the file is named `.scalafmt.conf` instead of `.not-the-default-path.conf`,
the second run does not rewrite the cache.

## Conclusion

`spotlessFormats` is recomputed on every `spotless` run unless the default path `.scalafmt.conf` is used.

## Cause

Reading `out/spotlessFormats.json` and decoding the `ScalaFmt.configFile` field reaches this code:

```scala
if t.startsWith("ref:") then RelPathRef(upickle.read[PathRef](t))
```

where `t` is the Scala string `ref:v0:...`.
Because `ref:v0:...` (without quotes) is not valid JSON, it fails with:

```
ujson.ParseException: expected json value got "r" at index 0
```

Mill catches the exception, treats the cache entry as unreadable, and recomputes `spotlessFormats`.

## Proposed Fix

My PR replaces:

```scala
upickle.read[PathRef](t)
```

with:

```scala
upickle.read[PathRef](ujson.Str(t))
```

so `ref:v0:...` is decoded as a JSON string value.
