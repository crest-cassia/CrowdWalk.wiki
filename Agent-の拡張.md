# 拡張に関係するAgentクラスの変数・メソッド

## EvecuationAgent
* 移動関係
  * `current_link`: 現在のリンク。
  * `prev_node`: リンク上の後方のノード。(direction によって、current_link の fromNode または toNode)
  * `next_node`: リンク上の前方のノード。(direction によって、current_link の toNode または fromNode)
  * `position`: リンク上の位置。リンクの fromNode からの距離。
* abstract methods
  * `prepareForSimulation()`: シミュレーションの開始時に呼ばれる。(?)   
  * `preUpdate()`:
  * `update()`

## RunningAroundPerson
* 移動関係
  + `speed`: 移動速度(?)
  + `direction`: リンク上の向き。toNode に向かっていれば、1.0。fromNode に向かっていれば、-1.0。
  + `preUpdate()`: ここで、スピードを決めている。また、スピードに応じて、移動(? `move_set`)している。
  + `move_set()`: 移動先の場所として `next_position` を決めている。
  + `update()`: `move_commit()` を呼んでいる。
  + `move_commit()`: position に next_position を代入。
    ただし、next_position が負あるいはリンクの長さより大きい時
    （リンクを通り過ぎている時）、
     次のリンクへ移る計算をする。
     その計算は、`navigate()`で行なっている。
  + `navigate()`: 次に選ぶべきリンクを決定している。
* ルート関係
  + `class CheckPoint`: 通過した地点(Node)情報。経由時刻などを含む。
  + `route`: 通過した地点情報列。CheckPoint の列。
  + `routePlan`: 計画されている経路。`class RoutePlan` のインスタンス。
    現在の経過状態を示す indexを中に持つ。

## WaitRunningAroundPerson

## NaiveAgent

## CapriciousAgent

## BustleAgent