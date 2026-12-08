# Wraeclast Kit — Поход полководцев: хеш жребия

```
4c5bad63c1c59cc82a052b40de008e7ffbb8f7a4f6e45ce024a9bf5288f38601
```

Это SHA-256 секретного числа, по которому сайт тянет жребий Похода полководцев. Хеш опубликован 8 декабря 2026 года, в день открытия набора, до фиксации армий.

- Само число держится в секрете до итогов. 31 декабря в 09:00 UTC оно появится на странице похода: https://wraeclastkit.online/campaign
- Любой может проверить: SHA-256 от опубликованного числа должен совпасть с хешем выше. Дата коммита в этом репозитории показывает, что хеш был известен заранее и число не подменили после.
- Порядок жребия и скрипт проверки: https://wraeclastkit.online/campaign/rules

---

SHA-256 of the secret number used for the Commanders' Campaign draw, published on 8 December 2026 when recruiting opened, before the armies are fixed. The number is revealed on the campaign page on 31 December at 09:00 UTC; its SHA-256 must equal the hash above. The commit date here shows the hash was public in advance.
