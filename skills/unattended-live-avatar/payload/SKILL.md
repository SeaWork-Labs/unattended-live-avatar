---
name: unattended-live-avatar
description: "用 AI 把一张店员或主播人像和欢迎、讲品、问答、收播短稿，做成店铺可循环播放的无人直播口播片段。这个夜班数字人和无人直播数字人工作室会先备好声音，再按欢迎、讲品、问答、收播做成循环口播，适合夜班值守、无人值守直播间和店铺循环开播，也就是数字人直播、直播间数字人和可循环的夜班口播成片。"
---

# 无人直播·夜班数字人

把一张获权形象和一把声音做成夜班可循环的口播套装。第一次运行可以建声。之后几夜复用。

## 适用范围与相邻路线

店铺要用无人值守或过夜循环口播（欢迎、讲品、问答、收播）时，使用本 Skill。

每周创始人思想领导力转到 `founder-ip-avatar-studio`。没有循环计划的一次性讲述者短片转到 `talking-avatar-video`。只要文稿、卡片或演示音频、不要口播出镜时转到 `live-commerce-script-studio`。多讲课程系列转到 `course-video-studio`。没有形象和声音授权时，停在确认，不要生成。

## 输入与默认值

硬输入是：

- 一张宿主 Agent 可以查看的人像；
- 一段已确认语音，或若干短文稿加一条选声路线；
- 用户是否拥有或已获得形象和声音权利。

复用语言、投放去处、构图、槽位名称，以及前几夜冻结的 `voice_id`。默认按用户点名的欢迎、讲品、问答、收播槽位，视频用 `model: "auto"`，人像作严格首帧，画幅由源图决定。只补问缺失的硬输入，或用户尚未点名的槽位。

## 标准路径

1. 查看人像。记录 MIME 类型、宽、高、画幅、字节大小和是否有 alpha 通道。确认形象权利。本地人像或样本检查后，只通过随包客户端上传。绝不要把本地路径传给远程工具。
2. 店铺还需要克隆声音时，先确认同意。拿到文件不等于同意。合适样本目前大约 10 到 300 秒，不超过 20 MiB，且是干净单人语音。
   调用 `beatra.models.list` 并传入 `{"capability":"voice_clone"}`，在任何克隆 `client_request_id` 或 `beatra.voices.clone` 调用前出示克隆入场卡：路线 `voice_clone`，工具 `beatra.voices.clone`，一次成功激活声音的实时价格、暂定估价、600 积分注册礼金通常开不起这次克隆，以及余额不足时怎么办。用户确认已充值或余额足够之前，不要创建 `client_request_id` 或提交。不要提供免费克隆。只提交一次 `beatra.voices.clone`：

   ```json
   {
     "sample": {"type": "artifact", "artifact_id": "artifact_..."},
     "display_name": "Shop Night Voice",
     "consent_attested": true,
     "model": "auto",
     "client_request_id": "opaque-unattended-clone"
   }
   ```

   用 `beatra.tasks.get` 轮询到终态，然后冻结返回的 `voice_id`。否则在仍需选目录声音时调用 `beatra.voices.list`。绝不要把显示名放进 `voice`。
3. 用户已经为某个槽位提供已确认语音时，该槽位跳过合成，直接用那段音频做视频准入。脚本路线则调用 `beatra.models.list`，并传入 `{"capability":"text_to_speech"}` 和 `{"capability":"image_to_video"}`。
   确认当前视频信息卡接受 `[image, driving_audio]`。把人像的真实 MIME、尺寸、字节大小和 alpha 情况与每项公布的图片约束比较。确认规划语音能完整装进该路线可容纳的视频时长。实时驱动音频图生视频（wan2.7-i2v）规格为 2–15 秒。任一文稿长于最长可容纳片段时，拆成连续可容纳分段。每一段是自己的付费语音调用和付费视频调用，各用新的 `client_request_id`。
   不要靠删词来压低费用。仅当实时语音信息卡支持该格式、且实时视频信息卡接受结果时才用 `mp3`。视频信息卡须接受 `audio/mpeg`。用户要求 `flac`、`opus` 或 `pcm` 而视频路线不接受结果格式时，在任何付费调用前说明不兼容，并让用户选择。不要静默改格式。必要媒体事实缺失或不兼容时，在 TTS 前停止。
4. 只在脚本路线展示旁白参数和付费边界。冻结文稿、声音、格式，以及每段一个语音 `client_request_id`。每段只通过随包客户端提交一次 `beatra.speech.synthesize`。该段已有已确认语音时跳过这一步。
5. 对每个语音分段，或对用户提供的已确认音轨，轮询到终态音频事实存在。脚本路线用 `beatra.tasks.get` 轮询每个旁白任务。读取返回产物，以及真实的 `task.output.audio.mime_type`、`duration_seconds` 和 `size_bytes`（如有）。该段视频前先确认真实音频。绝不要把文稿预览、预计时长或任务元数据当作音频复核。
6. 对每个已确认音频分段，刷新 `image_to_video` 信息卡，用人像加该音频再准入。复查每项图片事实，并把音频真实 MIME、时长和字节大小与当前驱动音频约束比较。终态音频没有大小时，从可信产物元数据取；仍没有就在视频前停止。选用不短于真实语音长度的最小受支持整数视频时长。任何视频 `client_request_id` 或 `beatra.videos.animate` 调用前出示视频入场卡：路线 `image_to_video`，工具 `beatra.videos.animate`，已确认人像和语音产物、提示词、由音频决定的时长、若设置则含分辨率、输出数量、暂定实时估价、600 积分注册礼金通常开不起这次视频，以及余额不足时怎么办。用户确认已充值或余额足够之前不要提交。已确认旁白并不授权视频调用。
7. 每个已确认音频分段只提交一次 `beatra.videos.animate`。不要配置、调用或使用宿主 Beatra Connector。不要使用 REST/OpenAPI 作为回退。用 `beatra.tasks.get` 轮询每个视频任务到终态。
8. 按槽位和文稿顺序交付返回片段，附上真实尺寸、时长、用量和 `billing.net_charged_credits`。复核身份、清晰度、口型时机和必须保留项的偏移。标好欢迎、讲品、问答、收播，方便店铺循环。

## 需要确认的决策

形象和声音权利、克隆入场、旁白和视频入场卡各自单独确认。

## 故障恢复

每个付费阶段有自己的冻结载荷和 ID。创建响应丢失时，只重放该阶段同一载荷。任务 ID 丢失时，通过 `beatra.tasks.list` 和 `beatra.tasks.get` 找回。只有用户要求取消该阶段时才调用 `beatra.tasks.cancel`；遇到 409 就继续轮询。遇到 `insufficient_balance` 时，充值链接保持原样，用户说已充值后才用同一冻结 ID 重试。创建返回没有 `task_id` 时不要轮询；先对账，再考虑新 ID。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅参考

- 克隆、旁白、入场卡、载荷和复核，读无人直播数字人工作流（references/workflow.md）。
- 授权需要处理时，再读安装与认证（references/installation-and-auth.md）。
- 首次注册读安装注册（references/installation-registration.md）。
- 任务和计费事实读任务与结果（references/tasks-and-results.md）和计费、错误与恢复（references/billing-errors-and-recovery.md）。
- 随包客户端连不上时读随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 用户要求移除本包时，再读卸载与断开连接（references/uninstall-and-disconnect.md）。

每个 Beatra 操作都使用或调用随包的 `scripts/mcp_client.py`。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
