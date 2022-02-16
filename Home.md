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

## 学習方式まとめ

※`xxx`は調べているところ

|  大項目  |  中項目  |  小項目  |  内容  |  値  |  ファイル  |  備考  |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|  概要  |  学習方式  |  -  |  強化学習  |  -  |  -  |  -  |
|  設計  |  ネットワーク  |  -  |  deep_q_network  |  class MaskNet(nn.Module):  |  maskNet.py  |  -  |
|    |    |  Core(LIDAR)  |  (1, 1, 360)-->64  |  self.block_lidar = nn.Sequential  |  maskNet.py  |  -  |
|    |    |  Core(image)  |  (1, 3, 95, 160)-->64  |  self.block_image = nn.Sequential  |  maskNet.py  |  -  |
|    |    |  Core(merge)  |  Merge intermediate results(pose2+LIDAR64+image64=130)  |  w = torch.cat([pose, x, y], dim=1)    # (N, 130)  |  maskNet.py  |  -  |
|    |    |  Middle  |  130-->(192)-->64  |  -  |  maskNet.py  |  -  |
|    |    |  Head  |  64-->5  |  -  |  maskNet.py  |  使用  |
|    |    |  Head(duel)  |  64-->5  |  -  |  maskNet.py  |  未使用  |
|    |  入力  |  -  |  LIDAR,画像,得点  | self.action = self.agent.get_action(self.state, self.episode, policy, self.debug)  |  dqn_operation.py  |  -  |
|    |    |  -  |  得点Mask  |  self.mask = torch.FloatTensor(msk).view(1, 18)  |  dqn_operation.py  |  -  |
|    |  出力  |  -  |  前進,後退,回転(時計回り),回転(反時計回り),継続(5次元)  |  VEL = 0.2, OMEGA = 30 * 3.14/180<br>ACTION_LIST = [[VEL, 0],[-VEL, 0],[0, 0],[0, OMEGA],[0, -OMEGA],]  |  dqn_operation.py  |  -  |
|    |  ハイパーパラメータ  |  パス  |  学習したパラメータの保存先  |  SAVE_PATH = "models/20210311_0019.pth" <br> LOAD_PATH = "models/20210314.pth"  |  dqn_operation.py<br>dqn_self_play.py  |  -  |
|    |    |  BATCH_SIZE  |  重み更新時の単位。値が大きいほど平均化される。  |  BATCH_SIZE = 16  |  dqn_operation.py  |  -  |
|    |    |  MEM_CAPACITY  |  Replay Memoryの値(個)  |  MEM_CAPACITY = 1000  |  dqn_operation.py  |  -  |
|    |    |  GAMMA  |  割引率。将来の価値をどれだけ割り引いて考えるか  |  GAMMA = 0.99  |  dqn_operation.py  |  -  |
|    |    |  PRIOTIZED  |  PRIOTIZED Queueを使うかどうか  |  PRIOTIZED = True  |  dqn_operation.py  |  -  |
|    |    |  Learning Rate  |  学習率。更新量をどれだけ現在のQ値に影響させるか。optimizeの際に使用する　 |  LR = 0.0005  |  dqn_operation.py  |  -  |
|    |    |  EPOCHS  |  1episodeの単位,1episode=N EPOCHS  |  EPOCHS = 20  |  dqn_operation.py  |  -  |
|    |    |  UPDATE_Q_FREQ  |  update_target_network()の頻度,episode/UPDATE_Q_FREQに1回更新する  |  UPDATE_Q_FREQ = 5  |  dqn_operation.py  |  -  |
|    |  学習  |  memory  |  Random Experience Replay  |  self.memory = RandomReplayMemory(capacity)  |  brain.py<br>replaymemory.py  |  未使用  |
|    |    |  memory(RER)  |  Prioritized Experience Replay  |  self.memory = PERMemory(capacity)  |  brain.py<br>permemory.py  |  使用  |
|    |    |  policy_net  |  Behavior Policy: 探索を⾏う⽅策  |  self.policy_net = MaskNet(self.num_actions, duel=False)  |  brain.py	  |
|    |    |  target_net  |  Target Policy: 探索を⾏う⽅策(DoubleDQN用のネットワーク、policynetよりも過去のもの)  |  self.target_net = MaskNet(self.num_actions, duel=False)  |  brain.py	  |
|    |    |  double dqn part  |  xxx  |  xxx  |  brain.py	  |
|    |    |  損失関数  |  「正解値」、「予測値」とのズレの大きさを計算する関数。F.smooth_l1_loss/Huber損失  |  loss = F.smooth_l1_loss()  |  brain.py  |  -  |
|    |    |  optimizer  |  パラメータ更新方式。Adam(Adaptive moment estimation)が最も安定すると言われている  |  self.optimizer = optim.Adam()  |  brain.py  |  -  |
|    |    |  行動選択  |  ε-greedy方策  |  POLICY = "epsilon"  |  dqn_operation.py  |  -  |
|    |    |  報酬  |  得点に応じた報酬を与える  |  def get_reward(self, past, current):  |  dqn_operation.py  |  -  |
|  評価  |  学習方針　  |  -  |  level2をターゲットにして学習させている  |  xxx  |  xxx  |  -  |

## 学習用サーバの通信処理

ROSの設計上、`ros node`に学習処理を実装していると`restart`時に学習処理が初期化されてしまう。  
`restart`の際に継続した学習をやり易くするべく、学習処理はサーバ上に分けて実装している。  

※`xxx`は調べているところ

|  大項目  |  中項目  |  小項目  |  内容  |  値  |  ファイル  |  備考  |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|  Agent  |  -  |  -  |  Agentの一般クラス。これがbrainのI/Fとなる。学習時はAgentServerから、推論時はdqn_self_playから呼ばれる。  |  -  |  agent.py  |  -  |
|    |  init  |  -  |  初期化時に呼ばれる  |  -  |  agent.py  |  -  |
|    |  update_policy_network  |  -  |  policyネットワークの更新  |  self.brain.replay()  |  agent.py  |  -  |
|    |  update_target_network  |  -  |  targetネットワークの更新(policynetと同期する?)  |  brain.update_target_network()  |  agent.py  |  -  |
|    |  get_action  |  -  |  今のstateから行動を取得する  |  -  |  agent.py  |  -  |
|    |  memorize  |  -  |  得た経験(state)をmemoryにpushする  |  -  |  agent.py  |  -  |
|    |  save_model  |  -  |  学習モデルをファイル出力  |  -  |  agent.py  |  -  |
|    |  load_model  |  -  |  学習モデルをファイル入力  |  -  |  agent.py  |  -  |
|    |  save_memory  |  -  |  memoryをファイル出力  |  -  |  agent.py  |  -  |
|    |  get_memory  |  -  |  memoryをファイル入力  |  -  |  agent.py  |  -  |
|    |  detach  |  -  |  クラスを破棄する処理  |  -  |  agent.py  |  -  |
|  AgentServer  |  -  |  -  |  Agentをサーバ上で扱うためのクラス。QueueCommunicatorを継承している。  |  -  |  agent_conn.py  |  -  |
|    |  init  |  -  |  -  |  -  |  -  |  -  |
|    |  wait  |  -  |  socket通信(port=5010)を受けとる  |  -  |  -  |  -  |
|    |  run  |  -  |  socket通信(port=5010)により受け取った要求を実行する  |  -  |  -  |  -  |
|  AgentClient  |  -  |  -  |  AgentServerのクライアント側のクラス。QueueCommunicatorを継承している。  |  -  |  agent_conn.py  |  -  |
|    |  init  |  -  |  -  |  -  |  -  |  -  |
|    |  update_policy_network  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  update_target_network  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  get_action  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  memorize  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  save_model  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  load_model  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  save_memory  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  load_memory  |  -  |  AgentServerへ要求をsendする  |  -  |  -  |  -  |
|    |  detach  |  -  |  クラスを破棄する処理  |  -  |  -  |  -  |
|  PickledConnection  |  -  |  -  |  sockect通信するためのクラス。Server/Client間の要求を通信する際に使用  |  -  |  connection.py  |  -  |
|    |  send  |  -  |  socketへ送信データを送る  |  -  |  -  |  -  |
|    |  recv  |  -  |  socketから受信データを取得する  |  -  |  -  |  -  |
|    |  close  |  -  |  socketを閉じる  |  -  |  -  |  -  |
|  MultiProcessJobExecutor  |  -  |  -  |  マルチスレッドでJOB実行するためのクラス（未使用かも）  |  -  |  connection.py  |  -  |
|  QueueCommunicator  |  -  |  -  |  Server/Client通信用の基本となるクラス(基底クラスと呼ぶ)。通信はQueueをPipe的に使用する  |  -  |  connection.py  |  -  |
|    |  init  |  -  |  初期化、_send/_recvスレッドを起動する。<br>スレッドを起動する理由はおそらく処理遅延をなくすため。メイン処理はqueueに入れた後処理を即返す。queue間の通信は別スレッドでゆっくりとする。  |  -  |  connection.py  |  -  |
|    |  shutdown  |  -  |  スレッドを停止する  |  -  |  connection.py  |  -  |
|    |  recv  |  -  |  データを取得する（input_queueからgetする）  |  -  |  connection.py  |  -  |
|    |  send  |  -  |  データを送信する(output_queueにputする)  |  -  |  connection.py  |  -  |
|    |  add  |  -  |  データをconnsにpushする(_recv用と思われる)  |  -  |  connection.py  |  -  |
|    |  disconnect  |  -  |  disconnectする  |  -  |  connection.py  |  -  |
|    |  _send_thread  |  -  |  送信用の関数、output_queueの送信データをsendする。  |  -  |  connection.py  |  -  |
|    |  _recv_thread  |  -  |  受信用の関数、input_queueへ受信データをputする。  |  -  |  connection.py  |  -  |

## 参考
資料  
[OpenAI: Emergent Tool Use from Multi-Agent Interaction](https://openai.com/blog/emergent-tool-use/ )  
[OpenAIのかくれんぼ強化学習の論文を読んだ](https://pira-nino.hatenablog.com/entry/introduce_openai_hide-and-seek)  
[DQNからRainbowまで 〜深層強化学習の最新動向〜](https://www.slideshare.net/juneokumura/dqnrainbow)  
[化学系エンジニアがAIを学ぶ](https://schemer1341.hatenablog.com/entry/2019/09/11/225436)  
動画  
[【nnablaRLアルゴリズム解説】Deep Q-Network (DQN)](https://www.youtube.com/watch?v=Rr2sI1JsAh4)  
[テトリスをAIに学習させてみた](https://www.youtube.com/watch?v=D7rjGRoiCeM)  
[【1-3: 強化学習の概要】みんなの強化学習講座](https://www.youtube.com/watch?v=aKHXXgAo_rA)  