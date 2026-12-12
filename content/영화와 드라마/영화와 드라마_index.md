```base
filters:
  and:
    - file.inFolder("영화와 드라마")
    - file.ext == "md"
    - file.name != "영화와 드라마_index"
    - file.name != "index"
properties:
  file.name:
    displayName: 작품
views:
  - type: table
    name: 본 영화와 드라마
    order:
      - file.name
      - 종류
      - 분야
    sort:
      - property: file.name
        direction: ASC
```
