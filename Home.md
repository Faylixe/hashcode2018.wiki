# Google Hash Code 2018

##

- http://sametmax.com/remplacer-les-threads-avec-le-module-multiprocessing-en-python/
- http://serge-sans-paille.github.io/pythran-stories/pythran-tutorial.html

## Test round

### A naive greedy approach

```python
r, c, l, h, pizza = load_dataset()
slices = []
for i in range(r):
    offset = 0
    cells = 0
    mushroom = 0
    tomato = 0
    for j in range(c):
        cells += 1
        if pizza[i][j] == 'T':
            tomato += 1
        elif pizza[i][j] == 'M':
            mushroom += 1
        if mushroom >= l and tomato >= l:
            slices.append((i, offset, i, j))
            offset, tomato, mushroom, cells = j + 1, 0, 0, 0
        if cells == h:
            offset, tomato, mushroom, cells = j + 1, 0, 0, 0
print(len(slices))
for pslice in slices:
    print('%d %d %d %d' % pslice)
```

This solution reach 590K point.

## Slack webhook

| round         | webhook
| ------------- | ------- |
| Pizza         | https://hooks.slack.com/services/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 |
| Qualification | https://hooks.slack.com/services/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 |