# 拡張に関係するAgentクラスの変数・メソッド
## EvecuationAgent
* abstract methods
  * `prepareForSimulation()`: シミュレーションの開始時に呼ばれる。(?)   
  * `preUpdate()`:
  * `update()`
## RunningAroundPerson
* 移動関係
  + `speed`: 移動速度(?)
* ルート関係
  + `class CheckPoint`: 通過した地点(Node)情報。経由時刻などを含む。
  + `route`: 通過した地点情報列。CheckPoint の列。
  + `routePlan`: 計画されている経路。`class RoutePlan` のインスタンス。
    現在の経過状態を示す indexを中に持つ。