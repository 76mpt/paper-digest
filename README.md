# Paper Digest

每日論文日報（世界模型 / Vision-Action 為主，Pose、RAC、Event 為輔），由 Claude Code 雲端 routine 於東京時間週一～五 11:00 產生。

- `digests/YYYY/YYYY-MM-DD.md`：每日日報
- `context/`：研究方向備忘錄與 memory 快照（從主力電腦用 `sync_context.sh` 同步，請勿在別處手動修改）
- `notes/`：值得單獨記下的論文筆記（讀全文，含和我方向的關係與待驗證假說），索引在 `notes/README.md`
- `seen_ids.txt`：已列過的 arXiv ID
- `SETUP.md`：設定說明（另一台電腦怎麼用、同步方式、待處理事項）

## 最近的日報
<!-- DIGEST-INDEX -->
- [2026-12-26](digests/2026/2026-12-26.md)：WAM Beats VLA 用相同動作專家與資料受控比較，影片主幹的 WAM 在 114 個任務贏 62 個、優勢全來自影片監督；JASPER 端到端訓練後讓 policy 讀想像的未來最多 +15 點；Strongly Language-Centric WM 🚩 主張用密集文字狀態減少 rollout 漂移，是無語言路線的反方；Semi-Supervised IDM 標註人體影片勝過 latent action，Hi-H2H 發現機器人關節空間監督勝過人體 pose。
- [2026-12-25](digests/2026/2026-12-25.md)：DreamTamer 發現 action-conditioned 世界模型只換 seed 就改變互動結果，只用影像相似度 reward 後訓練會學到壓掉手臂動作來騙分；ReCycle（ICLR 2027）用 cycle-consistency 讓無動作影片監督 latent action；Ego2Dex 🚩 把人手 pose 與機器人關節學成共享 latent 接上 WAM；RhythmFlow（WACV 2027）用「心率對重取樣等變」做 label-free TTA，可搬到 RAC。
- [2026-12-24](digests/2026/2026-12-24.md)：Same Rankings 證明 visual reward 的離線排序分數高不代表 RL 有用（依分數挑 reward 不比隨機好），計數器 reward 必須拿 RL 結果證明；Tora-live 🚩（ICLR 2027）定義 contact-phase drift，接觸時機比感知品質退化得快；RAP 發現世界模型多搜幾輪、預測成本越低，執行反而越差；ReCASE、PIVOT 用一段參考示範校準品質與進度。
- [2026-12-23](digests/2026/2026-12-23.md)：RoboVIF 🚩 把「換一段示範，policy 會不會跟著換」做成 benchmark（22 個任務家族、每個場景配多段示範）；Closer is not always better 發現 SSv2 上常數和 V-JEPA 2 的 latent 誤差幾乎一樣（0.77 vs 0.76），挑對未來卻是 9.9% 對 87.1%；SSB-WM 🚩 只靠世界模型和不用 LLM 的 parser 模仿第三人稱影片；EvUBody（ICLR 2027）是 event 輔助上半身加手部重建的資料集。
- [2026-12-22](digests/2026/2026-12-22.md)：VLM 判官分不出「差一點」和「完成」（ICLR 2027，near-miss 讓重排序優勢少 30–61%），計數器 reward 要照同一協定測；無動作影片的未來監督能靜默讓 WAM 在特定視覺條件下從 95.5% 掉到 0.2%；Drift-WAM 一步出動作 45.5 ms、Solis 用 rolling diffusion 提高回饋頻率；Post-training 與 Action-coordinates 讓 JEPA 世界模型直接為規劃而訓練。
- [2026-12-19](digests/2026/2026-12-19.md)：WAMology 用 300 萬次閉迴路試驗拆解 WAM，拿掉影片 loss 在 LIBERO 沒差、在 RoboLab 從 38% 掉到 3%；ETCounts 🚩 把 self-similarity 注入 Video-LLM 做多動作長影片計數；WorldAtlas 🚩 顯示 19 個模型中 18 個的動作準確率從 30 秒到 60 秒下降；SwiftWAM 以不看語言的 IDM 在單張 4090 上 15–30 Hz 執行。
- [2026-12-18](digests/2026/2026-12-18.md)：Correlation Is Not Agreement 顯示世界模型評估器排序可完全正確、逐筆判定卻錯 46%（而且是悲觀方向，和 12-10 WorldTruth 相反）；LIBERO-Belt 要求重複次數不寫進指令、延遲計入模擬時間，沒有模型推廣到沒見過的重複深度；PhaseJEPA（AAAI 2027）把 JEPA predictor 換成閉式相位旋轉；Why JEPA Can Fail 證明 LeWM 型 loss 的最佳解可能對控制無用。
- [2026-12-17](digests/2026/2026-12-17.md)：Dream Exploitation 顯示夢中訓練的 controller 夢中分數和真實回報無排序相關、Under Pressure（AAAI 2027）量出 learned progress reward 權重越大越會「高 reward 低成功」，計數器 reward 要先證明不會被 RL 鑽；Action as anchor 的 loop matching 與 AP-JEPA 的時間尺度分離給先驗 (2) 理論骨架；PHASE 一段 RGB 示範指定新任務 🚩。
- [2026-12-16](digests/2026/2026-12-16.md)：Knowing When to Stop 指出 VLA 常「做到了又弄壞」，完成判斷要包含維持住；JEPAGeneralist（NeurIPS 2026）只蒸餾影片世界模型的時間差當 motion reward；WAMU 顯示 WAM 的 OOD 差距在 action stream 怎麼用影片表徵；I-WAM 用一段人體影片指定任務 🚩；凍結 JEPA 世界模型的 planner 一天五篇。
- [2026-12-15](digests/2026/2026-12-15.md)：CollaParte 顯示 action chunk 洩漏讓 policy 跟著示範節奏而非夥伴走（π0.5 停頓下 46%→10%）；V-JEPA 2 的方向表徵是閉合環、線性 probe 解得出卻控制不了；DECODE 指出長 rollout 漂移與自然運動綁在一起；LAXE、GLA 兩篇大規模 latent action 預訓練。
- [2026-12-12](digests/2026/2026-12-12.md)：MIRAI 不用動作標籤預訓練 latent WAM、在多個想像未來上邊際化動作；LTA 把 latent action 做成正交矩陣、組合性從結構長出來（漂移機制的結構性解法）；Arrow of Time 指出影片／世界模型能靠 codec 壓縮痕跡作弊；PhAIL 實機顯示 WAM 勝過 VLA，但 zero-shot 大語言模型最強；OPTIC 顯示 in-context 模仿只跟位置不跟物體 🚩。
- [2026-12-11](digests/2026/2026-12-11.md)：LeCun 掛名的 EgoExoWM 用解析 ego 模型加學出來的互動殘差，參數約少三分之二、控制頻率改變也撐得住 👤；Lend Me Your Hands 只用 egocentric 人體影片預訓練 WAM，拿到機器人預訓練約 90% 的效益；Claws 每步離散化讓 Atari rollout 幾千步零錯誤 🚩；GeoAuto 受控比較顯示幾何要當輸出監督、不當輸入。
- [2026-12-10](digests/2026/2026-12-10.md)：VR4WAM 訓練 100 多個 WAM 顯示表徵 latent 優於重建 latent、第二空間要當目標不當輸入；RoboKata 指出 in-context WAM 沒在讀示範、改用嚴格成功率 🚩；MoBridge 用 TCP 與手指關節監督跨 embodiment latent action 🚩；WorldTruth／ActRefiner 量出世界模型評估 policy 時過度樂觀；VET 純影像任務介面 🚩。
- [2026-12-09](digests/2026/2026-12-09.md)：DemoShift-Bench 顯示示範影片條件的 policy 無法「重複任務、調整速度」🚩；WE-Dream 的 latent-action 預訓練比 hand-pose 監督高 20–40 點；影片世界模型追不上 SO(3) 旋轉、轉回原處就失準 🚩；單一 IMU 計數已不是瓶頸、set 邊界才是 🚩；Physics-IQ 的 CI 比排行榜差距還大。
- [2026-12-08](digests/2026/2026-12-08.md)：LeCun 掛名的 DOLA 用相鄰幀 embedding 差當 latent action（線性探針最佳）👤；LeWM 型模型在 agent 變慢時把移動距離高估 4 倍，縮放動作即修復（NeurIPS ws）；LiteVA 用 task ID 取代語言、Orin 上 14.2 ms 🚩；Re-Aim 指出軌跡對齊藏掉 75–95% 的相機漂移 🚩。
- [2026-12-05](digests/2026/2026-12-05.md)：latent action 在環境內可解碼、跨環境轉移很差（NeurIPS ws）；CREST 用累計事件數監督 VLA 的完成判斷；WBench-Long 評 17 個世界模型到一小時 🚩；兩篇 RAC（dm-dt 週期回歸、Rule2Referee）🚩；Hori 學長的 EvEgoIMU（event + IMU pose）。
- [2026-12-04](digests/2026/2026-12-04.md)：開源 27B WAM Praxis-1 顯示誤差主要來自想像的未來而非動作 readout；WACA 指出外觀分不出的未來成功率差 21 點；episode 長度就能預測失敗（AUROC 0.997）；EventWorld 只用 event 預測未來幾何。
- [2026-12-03](digests/2026/2026-12-03.md)：WAM 用大量無動作影片加少量動作示範即追平全標籤；CueBridge-WAM 以人體示範影片指定任務、勝過語言條件 🚩；KATok 把動作 token 拆成內容與節奏；DreamPulse 用 event 監督 WAM 的幀間動力學、延遲降 64%。
- [2026-12-02](digests/2026/2026-12-02.md)：DiffRAC 用凍結 video diffusion 的時間 attention 數重複動作 🚩；Persistence Floors 量 4 個 latent 世界模型「複製上一幀」的分數並提出 lift；The Latent Clock 指出 latent 時間壓縮讓快速事件失敗；Measuring the Planner 把 55% 的 planning 失敗歸給 CEM。
- [2026-12-01](digests/2026/2026-12-01.md)：WAM vs VLA 受控比較：把延遲算進去後 WAM 優勢消失、兩者在 chunk 交界都跳 19 mm；GroundedDream 對齊多段 rollout 動態後做世界模型內 RL；SeGo-WAM 證明 action 只需語意和幾何；LongWM-Bench 評 12 個互動世界模型的 60–180 秒 rollout 🚩。
- [2026-11-28](digests/2026/2026-11-28.md)：目標日 Fri, 27 Nov 2026 arXiv 沒有公布（感恩節假期），今天沒有新論文。
- [2026-11-27](digests/2026/2026-11-27.md)：NWM 稽核發現訓練和 rollout 的動作編碼不一致，只修輸入誤差就降 42%；WorldReforge 顯示 5 個機器人世界模型幾乎贏不了「複製第一幀」；CoDiCount 用 codec 運動向量幫 VLM 數重複次數 🚩；CoWM 單一人體示範轉機器人 🚩。
- [2026-11-26](digests/2026/2026-11-26.md)：Agent-State LAM 先學代理人物理狀態再推 latent action（P2 的同動機對手，有 code）；Any2Act 用單一示範（含人體影片）指定沒看過的任務並追蹤示範進度 🚩；SimPWM 凍結模擬物體測影片世界模型是否真的跟著條件走。
- [2026-11-25](digests/2026/2026-11-25.md)：DexLatentWorld 在點雲上從人手示範學跨 embodiment 的 3D latent action 🚩；Entangle 用一段人體影片當 context 指定任務的 WAM 🚩；DriveOddsBench 預先登記檢驗 11 個駕駛世界模型，全部低估不確定性。
- [2026-11-24](digests/2026/2026-11-24.md)：EgoLAM 用實測手腕運動監督 latent action、相機運動另給 forward model 🚩；FlowScope 受控比較顯示公制 3D scene flow 預訓練勝過 2D tracks 與 scale-free 3D；Round-Trip Check 發現 CEM 越優化越會丟掉已解出的問題。
