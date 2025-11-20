下面用 1022 做例子，把“玩家点击 bet_normal 一次摇奖”的端到端链路讲清楚（从按钮 → 发包 → 收包 → 结果逻辑管线 → UI/动画），并指出 1022 相对通用逻辑的特化点。

**整体时序**
- 按钮点击: `bet_normal` 按钮回调（通常在 `SlotController`）读取下注档位（`betAmountManager`），组装下注数据。
- 发送投注: 通过事件派发或直接调用触发 `GameManager.c2SSlotsBet(betData)` → `encodeC2S_SlotsBet` → `netManager.handler.sendMessage(route.C2S_SlotsBet, ...)`。
- 接收投注结果: 服务器返回 → `GameManager.s2CSlotsBet(msg)` 解码 → 校验 `code==OK` → `eventManager.dispatchEvent(<投注结果事件>, data)`。
- 结果分发至机台: `SlotMachine.onLoad()` 订阅 `<投注结果事件>`（项目里用 `SlotConfig.EventReciveBetResult`；它与 `GameManager` 派发的 key 在配置中对齐），回调 `onReciveBetResult(betResponse)`。
- 结果转换: `SlotMachine.transformServerResultToClientResult(result)` 生成 `ClientResult`（二维符号数组、`effectiveBet`、`sub_results` 的索引/上下文等）。
- 执行主管线: `await this.pipeline.execute(clientResult)` 串行执行注册的处理器（1022 的顺序见下）。
- 子结果与特效: 管线中按需触发 `subPipeline`（逐个子结果）与（在标准机台中）`effectPipeline`/`subEffectPipeline`。
- 结束派发: 处理完成后 `eventManager.dispatchEvent(SlotConfig.EventBetEnd)`，UI可据此解锁按钮等。

**GameManager 侧关键点**
- 发送: `c2SSlotsBet(betData)` → 仅发送 `game_id` 与下注字段（`bet`, 由 UI/Bet 管理器决定）。
- 接收: `s2CSlotsBet(msg)` → `decodeS2C_SlotsBet` → OK 时 `dispatchEvent("S2C_SlotsBetMsg", data)`（或项目里映射为 `SlotConfig.EventReciveBetResult` 统一给机台层）。
- 错误: 非 OK → `showResponseError(code)` 统一弹窗+reload，并广播 `SlotConfig.EventResponseError`。

**SlotMachine 通用处理逻辑**
- 订阅: `eventManager.addEventListenner(SlotConfig.EventReciveBetResult, this, this.onReciveBetResult)`.
- 收到结果: `onReciveBetResult(betResponse)` → `clientResult = transformServerResultToClientResult(betResponse.result)` → `await this.pipeline.execute(clientResult)` → `dispatch EventBetEnd`。
- 转换细节:
  - `effectiveBet = bet_value * bet_multiple`
  - `symbols`: 一维结果转二维（按列组织，便于滚轴渲染）
  - `winLinesDetail`: `IntArray[]` 转 `number[][]`
  - `sub_results`: 为每个子结果补充 `index/isLast/previousResult/nextResult/parent`

**1022 专属差异与管线顺序**
- 初始化管线 `Slot1022Machine.initPipeline()`:
  - 主管线 `pipeline` 顺序:
    1) `processBalanceAfterBet`: 先把“投注后余额=结果余额-本次中奖额”写入 UI（先扣款、中奖再返还的视觉节奏）
    2) `processStopSpinning`: 停轴与停止表现（1022 重写了逻辑，见下）
    3) `processSubResult`: 若存在子结果（大奖 bonus 步进），逐个执行子管线
    4) `processWinAmount`: 底部提示/中奖金额滚动与表现
    5) `processBigWin`: 超阈值大奖弹窗与 NPC 动画
    6) `processFinalBalance`: 结算最终余额与盈利
  - 子管线 `subPipeline` 顺序:
    - `bigWinScrolling`: 子结果滚动与停轴（大奖步进切换）
    - `fixedBigWinSymbols`: 展示大奖行、高亮与全赢表现（最后一子结果时额外处理）
- 停轴特化 `processStopSpinning`:
  - 若 `Slot1022Config.BigWinModeStart`（即服务端 `extra_data.bonus_data` 存在，见下），则：
    - 播放 NPC 入场 `AijiSpineState.FREE_GAME`、更新根节点缩放态（震撼效果）
    - 不走通用 `reelController.stop(result)` 停轴
  - 否则：走通用停轴 `await this.reelController.stop(result)`
- 中奖表现:
  - `processWinAmount`: 若 `win_amount <= 0`，仅提示“未中奖”态；否则播放中奖金额与（若有）乘数飞行等表现
  - `processBigWin`: 若五条线皆中，先播“满线”动画；若 `win_multiple_total` 超过 `big_win_config.WinRatio[0]`，加载 `WindowBigWin`，设置中奖金额并播放 NPC 获奖动画
- 结算:
  - `processFinalBalance`: 将 `result.balance_after` 写入余额，把本次 `win_amount` 记录到“盈利”显示；若处在大奖模式，重置根节点缩放态为默认

**1022 的服务器数据适配（大奖 bonus）**
- `transformServerResultToClientResult` 中对 `result.extra_data?.bonus_data` 的处理：
  - 置位 `Slot1022Config.BigWinModeStart = true`，记录大奖符号 ID
  - 将 `bonus_result_list` 映射为 `sub_results`（补齐 `index/isLast/parent/symbols/winLinesDetail`）
  - 判定 `BigWinIsAllWin`：如果主结果 `win_result` 全是 true，则进行“全赢”收尾表现
  - 若未含 `bonus_data`：重置 `BigWinModeStart/BigWinSymbolId/BigWinIsAllWin`
- 子管线细节：
  - `bigWinScrolling`: 若存在 `previousResult`，先做一次自由子结果滚动 `freeSubResultSpin()`，按当前转速决定 1s/0.5s 延迟，再 `await freeStop(result)` 落位
  - `fixedBigWinSymbols`:
    - `amountBigWinRewardLine(result)` 展示大奖行奖励
    - 若是最后子结果：
      - `BigWinIsAllWin` 时可 `showAllWinSymbol(...)` 做整屏统一高亮
      - 满 5 线时 `playMaxWinLineAnimation()`

**常见事件与日志对照（便于排查）**
- 发送投注: `GameManager.c2SSlotsBet`（route: `C2S_SlotsBet`）
- 收到结果: `GameManager.s2CSlotsBet` → 派发到机台的事件（配置为 `SlotConfig.EventReciveBetResult`）
- 管线日志: 
  - “投注结果管线 -> 玩家投注后余额变化处理器”
  - “投注结果管线 -> 结束旋转处理器”
  - “投注结果管线 -> 子结果处理器”
  - “投注结果管线 -> 中奖金额处理器”
  - “投注结果管线 -> 大奖动画处理器”
  - “投注结果管线 -> 玩家最终余额变化处理器”
- 子管线日志:
  - “子结果管线 -> 子结果X -> …处理器”

**渲染与管线的关系**
- 这些“管线”是逻辑/表现调度顺序，不改变 Cocos 的实际渲染排序。真实渲染由场景树层级、`UIManager` 的 Layer 和 zIndex/Camera 控制。
- 管线通过 `await` 串行，保证视觉流程连贯；内部如需并行动画，可在单处理器里 `Promise.all`。

如果你愿意，我可以进一步：
- 指定你这边按钮点击的实际回调函数名，并把“从回调到 `GameManager.c2SSlotsBet`”的几行代码路径标出来；
- 或加一段“1022 单次摇奖时序图（含事件名与关键函数）”小图谱，方便团队培训与排障。
