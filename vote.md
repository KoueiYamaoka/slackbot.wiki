# 数字投票機能

:one: や :two: などの数字を Bot が Add reaction し，Add reaction による投票フォームを作成します．

## 使い方

- 行頭に `vote 2-4` あるいは `投票 2-4` が含まれたメッセージを送ると Bot が :two: :three: :four: を Add reaction してきます．他のメンバーも :two: :three: :four: を Add reaction することによって投票することができます．
- 行頭に `vote 4` あるいは `投票 4` が含まれる場合，Bot は :one: :two: :three: :four: をAdd reaction します．
- 投票は :zero: から :keycap_ten: の範囲で作成することができます．

## 注意

- 現在の実装では数字を飛ばして投票フォームを作成することができません．
- 現在の実装では数字が小さい方から順に Add reaction されるようにするため，Add reaction ごとに `time.sleep()` を使っています(要検討)．数字が Add reaction されるのが遅くても待ってあげて下さい．