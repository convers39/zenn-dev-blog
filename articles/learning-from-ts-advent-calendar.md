---
title: "TSアドベントカレンダー2024からの学び"
emoji: "💯"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["typescript"]
published: false
---


### `...`の魔法

### template literalからstring literalへ

こちらはDay 11の問題です。

```ts
import type { Expect, Equal } from 'type-testing';

const existingExcuses = {
  karaoke: ['Kendrick Lamar, Opeth'],
  margarita: 'Peppermint-Jalapeño Mojito',
}

const helpingTheReindeer = {
  helping: 'the reindeer',
} as const;
declare const Excuse0: Excuse<typeof helpingTheReindeer>;
const excuse0 = new Excuse0({
  ...existingExcuses,
  ...helpingTheReindeer,
});
type t0_actual = typeof excuse0;
type t0_expected = "helping: the reindeer";
type t0 = Expect<Equal<t0_actual, t0_expected>>;

const eatingFudge = {
  eating: 'fudge',
} as const;
declare const Excuse1: Excuse<typeof eatingFudge>;
const excuse1 = new Excuse1({
  ...existingExcuses,
  ...eatingFudge,
});
type t1_actual = typeof excuse1;
type t1_expected = "eating: fudge";
type t1 = Expect<Equal<t1_actual, t1_expected>>;
```

問題を見ると気づいた点として
- expectedのタイプは、`"${key}: ${value}`のリテラルタイプ
- `new`を使って初期化できる
- 引数として新しい`k:v`ペアのオブジェクトを追加している

結果的に欲しいのはリテラルタイプなので、その通りに構築が必要。かつkeyとvalueを抽出することが必要で、ここは`Extract`の運用が考えられるでしょう。

```ts
type Input = Record<string,string>;
type Key = Extract<keyof Input, string>;
type Value = Input[Key];
type Output = `${Key}: ${Value}`;
```

次に`new`が使えるところです。これは一瞬`class`作れば良いと誤解していましたが、タイプで定義したい場合は、関数にすれば良いでしょう。

```ts
type UseNew = {
  new(input: Input): Response;
}
```

最後に、引数として追加する`k:v`ペアがリテラルの抽出対象になるので、`Excuse<typeof input>`の`input`をジェネリックに抽象化する必要があります。

```ts
type Key<Input extends Record<string, string>> = Extract<keyof Input, string>;
```

全部合わせてまとめるとクリアです。

```ts
type Excuse<Input extends Record<string, string>> = {
  new(input: Input): `${Extract<keyof Input, string}: ${Input[Extract<keyof Input, string>]}`
};

// もしくは
type Excuse<T extends Record<string, string>, K extends Extract<keyof T, string> = Extract<keyof T, string> > = {
  new(_: T): `${K}: ${T[K]}`;
};
```
