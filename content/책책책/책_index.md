```base
filters:
  and:
    - file.inFolder("책책책")
    - file.ext == "md"
    - file.name != "책_index"
    - file.name != "index"
properties:
  file.name:
    displayName: 책
views:
  - type: table
    name: 읽은 책
    order:
      - file.name
      - 글쓴이
      - 옮긴이
      - 출판사
      - 출판연도
    sort:
      - property: file.name
        direction: ASC
```
