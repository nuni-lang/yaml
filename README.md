# nuni/yaml

Reads and writes [YAML](https://yaml.org) 1.2 in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/yaml
```

```nuni
module Main exposing (main)

import Yaml


type alias Service =
    { image : String, ports : List Int }


main : String
main =
    case Yaml.decode "image: nginx:1.10\nports: [80, 443]\n" of
        Ok service ->
            imageOf service

        Err error ->
            Yaml.errorToString error


imageOf : Service -> String
imageOf service =
    service.image
```

A plain text is what the type asks for: a `String` that is written as `1.10`, `no` or `2026-01-02` is that text, and never something else.
`Yaml.Value` is for a text whose shape is not known. It passes the [YAML test suite](https://github.com/yaml/yaml-test-suite).

All of it: `nuni doc Yaml` and `nuni doc Yaml.Value`.

## Where it is made

This repository is written from [`packages/yaml`](https://github.com/nuni-lang/nuni/tree/master/packages/yaml) of nuni, where its issues and
changes belong. nuni is an alpha version, so both may change.

`tests/yaml-test-suite.json` is made of that suite, under [its licence](tests/yaml-test-suite-LICENSE). It is under the [MIT licence](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), as you like.
