| system | function id | function name | function description | satus |
|--------|-------------|---------------|----------------------|-------|
| S1 能量球微客户端 | S1-F01 | BLE 连接管理 | 负责与手机智能体建立/维持 BLE 连接，支持配对、重连、心跳 | not started |
| S1 能量球微客户端 | S1-F02 | 能量球能力描述上报 | 上报设备 capabilities（灯、震动、触摸、扩展接口） | not started |
| S1 能量球微客户端 | S1-F03 | 触摸/按键事件采集 | 采集触摸、按键等低频传感事件并上报 | not started |
| S1 能量球微客户端 | S1-F04 | 执行灯光指令 | 根据手机指令执行灯效反馈 | not started |
| S1 能量球微客户端 | S1-F05 | 执行震动指令 | 根据手机指令执行震动反馈 | not started |
| S1 能量球微客户端 | S1-F06 | 标准扩展接口 | 为未来不同“机体”提供统一扩展协议 | not started |
| S2 手机智能体 | S2-F01 | BLE 协议适配层 | 接收/发送能量球事件与指令 | not started |
| S2 手机智能体 | S2-F02 | 会话状态机 | 管理 idle/listen/think/speak 状态 | not started |
| S2 手机智能体 | S2-F03 | 音频采集与 VAD | 负责手机侧录音与语音起止检测 | not started |
| S2 手机智能体 | S2-F04 | ASR 语音识别 | 将语音转为文本并给出置信度 | not started |
| S2 手机智能体 | S2-F05 | TTS 语音合成 | 将文本转为语音并播放 | not started |
| S2 手机智能体 | S2-F06 | 能量球反馈路由 | 将云端/本地反馈转为灯/震动指令 | not started |
| S2 手机智能体 | S2-F07 | 本地工具调用框架 | 执行受控的本地工具 | not started |
| S2 手机智能体 | S2-F08 | 本地代码执行沙箱 | 执行云端生成的受控脚本 | not started |
| S2 手机智能体 | S2-F09 | 端云通信模块 | 与云端推理平台双向通信 | not started |
| S2 手机智能体 | S2-F10 | 端侧日志与遥测 | 上报性能、错误、行为数据 | not started |
| S3 云端推理平台 | S3-F01 | 会话接入 API | 接收来自手机的会话/指令 | not started |
| S3 云端推理平台 | S3-F02 | 课程上下文注入 | 将课程 step 信息注入推理上下文 | not started |
| S3 云端推理平台 | S3-F03 | Planner（规则版） | 根据课程规则规划下一步动作 | not started |
| S3 云端推理平台 | S3-F04 | 工具检索与选择 | 优先选择用户私有，再公共工具 | not started |
| S3 云端推理平台 | S3-F05 | 云端沙箱执行 | 在隔离环境中执行生成代码 | not started |
| S3 云端推理平台 | S3-F06 | 本地下发执行控制 | 将部分代码推送至手机执行 | not started |
| S3 云端推理平台 | S3-F07 | 推理结果汇总 | 汇总结果并返回手机智能体 | not started |
| S4 云端培训平台 | S4-F01 | 课程列表与搜索 | 提供课程浏览、搜索、选课 | not started |
| S4 云端培训平台 | S4-F02 | 课程内容管理 | 管理课程结构、step、素材 | not started |
| S4 云端培训平台 | S4-F03 | 学习进度记录 | 记录每个 step 完成情况 | not started |
| S4 云端培训平台 | S4-F04 | 学习成果生成 | 生成课程成果对象 | not started |
| S4 云端培训平台 | S4-F05 | 成果部署到手机 | 将成果部署为手机侧能力 | not started |
| S4 云端培训平台 | S4-F06 | 成果部署到云端 | 注册为用户私有工具（占位） | not started |
| S5 AI 助手 | S5-F01 | 课程上下文加载 | 在课程开始时加载上下文 | not started |
| S5 AI 助手 | S5-F02 | 学习行为监测 | 监测用户操作与练习行为 | not started |
| S5 AI 助手 | S5-F03 | 即时指导与纠错 | 根据规则/上下文给出学习建议 | not started |
| S5 AI 助手 | S5-F04 | 助手提示输出 | 输出文本/语音形式的指导 | not started |
