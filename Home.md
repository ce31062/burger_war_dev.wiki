# 随時更新<br>
burger_war_dev (AIグループ)<br>

*1. "dqn_operation.py" (誤りを含んでいる可能性あり)<br>
* parametersについて ※下記の設定はdefault<br>
    ONLINE = True<br>
    　オンライン学習 (行動する毎に逐次的に学習)<br>
    POLICY = "epsilon"<br>
　　ε-greedy方策 (学習始めはできるだけランダムに行動、学習が進むと最適行動のみ選択させる)<br>
    DEBUG = True<br>
　　複数機能の切り替えに使用されている。確認中。<br>
　　game_state=="running" (ゲーム中)に、ONLINE and DEBUG == Trueならばオンライン学習させている。<br>
　SAVE_PATH = "../catkin_ws/src/burger_war_dev/burger_war_dev/scripts/models/20210311_0019.pth"<br>
        モデル保存先を絶対パスで指定。ここは手打ちで変更する必要あり。<br>
　　将来的に動的にファイル名を変更する仕様にしたほうが良さそう。(dqn_self_operation.pyはそのようになっている)<br>
　　現在の仕様では、学習モデルの履歴が辿れなくなる。<br>
　LOAD_PATH = None<br>
　　defaultはNoneになっているが、学習を再開させたいモデルを絶対パスで指定できる <br>


2. 改善案 (just idea)<br>
学習のさせ方<br>
　・理論的に、方策はε-greedyのままでいじらないほうが良さそう<br>
　・autotest.shではrestart毎に敵のレベルが上がるが、勝率に応じて徐々に段階踏ませて学習させた方が良い? (RPGゲーム的)<br>
　・必ずモデルは履歴を辿れるように、更新毎にリネームするようにする (dqn_self_operation.py参照)<br>
　・現状、敵の位置は学習の特徴量になっていないと思われる。敵の位置、敵の前後横の向きは検出して学習に利用した方が良い?<br>
評価<br>
　・episode (試合数), epoch(モデル更新回数), 敵のレベル, 盤面解析(勝った盤面, 負けた盤面をテーブルデータで記録)<br>
　・機械学習でAgentのモデルを向上させるだけでなく、人間も目視で勝利の傾向を把握できるように可視化する。(分析目的にも利用する) <br>
