```base
filters:
  and:
    - file.inFolder("게임")
    - file.ext == "md"
    - file.name != "게임_index"
    - file.name != "index"
properties:
  file.name:
    displayName: 게임
views:
  - type: table
    name: 해 본 게임
    order:
      - file.name
      - 종류
      - 분야
    sort:
      - property: file.name
        direction: ASC
```
