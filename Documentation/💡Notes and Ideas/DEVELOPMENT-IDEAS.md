# Development ideas — INSTRUMENT.Counter

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## A table adds controls

The panel note says that a `<Model>.komand` beside `<Model>.gui` is what adds controls. The panel is ready to grow one model at a time.

## One baseline for six boxes

The six models share `_komand/baselines/Counter.json`. The baseline was a Python literal before; it is data now, so a change is a readable diff.
