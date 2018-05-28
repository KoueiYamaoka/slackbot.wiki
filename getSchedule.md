# 一日の予定を Slack で確認

ASP で運用している teamup のページから任意の日付のスケジュール一覧を取得します．
- ```event``` で今日の予定が取得できます．
- ```event -t``` で明日の予定が取得できます．
- ```event -d YYYY/MM/DD``` で指定した日付の予定を取得できます．```YYYY``` は2000年代なら上位2桁を，今年なら年を省略できます．例えば ```2018/5/25 == 18/5/25 == 5/25``` です．

### 開発者向け
イベント情報を get した時に得られる情報一覧(固定されたイベントを確認しにいった時)

|all_day|終日イベントかどうか|
|version|イベントのバージョン|
|series_id|繰り返しイベントの最初のイベントid|
|creation-dt|イベント作成日時|
|subcalendar_id|サブカレンダーのid|
|delete-dt|イベントが削除された日時|
|end-dt|終わる日時|
|readonly|readonlyかどうか|
|start_dt|始まる日時|
|rsstart_dt|繰り返しイベントについて，最初のイベントの日時|
|id|イベントid|
|remote_id|ユニークなid|
|who|割り当てられている人|
|ristart_dt|繰り返しイベントの時，今回のイベントの開始日時|
|location|場所|
|title|イベントタイトル|
|tz|タイムゾーン|
|rrule|繰り返しの設定|
|subcalendar_ids|サブカレンダーのidセット|
|update_dt|最終更新日時|
|custom|現在は使用不可|
|notes|メモ欄|
