# Skill 仓库

陶成忠的 AI Skill 收藏库：搜集所有可用技能，按用途分类整理。
**总览（更新于 2027-01-01）**：内置技能 59 个（11 分类）· 自定义技能 116 个 · 外部候选若干（未安装，见文末）。
使用约定：回答问题前先查本仓库与已装 skill，有匹配按其流程办；安装新 skill 先安全扫描、主人确认、只装免费。
## 目录

- [自定义技能](#自定义技能116)（音乐/视频/3D游戏/写作/研究工具）
- [内置技能](#内置技能59)（11 分类）
- [外部候选（未安装）](#外部候选未安装)
- [经验沉淀与规则](#论坛经验沉淀25ch-技术板2026-12-27)（论坛/安全扫描/Godot自检/Skillify）

## 自定义技能（116）

### 音乐制作（5）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `music_production` | 音乐制作 | 完整歌曲流水线：作词→作曲→编曲→人声→混音→母带→MV，约180秒，完整五线谱 | 自建（主人长期标准） | ✅ 使用中 |
| `acestep_music` | ACE-Step 音乐技能包 | caption/歌词结构/BPM调性规划、MV、歌词转写方法 | ace-music/ace-step-1.5（MIT） | ✅ 已安装（无GPU只借方法） |
| `suno_music_workflow` | Suno 流程方法 | 写词韵律、风格提示词、母带响度、质检门 | bitwize-music-studio/claude-ai-music-skills（CC0） | ✅ 已安装（不接Suno） |
| `instrumental_composer` | 器乐作曲 | 纯器乐/游戏循环/MIDI分轨，逐音符可改 | owoevan-dev/music-skill（MIT） | ✅ 已安装（音色库未下载） |
| `gemjam_music` | GemJam 音乐包 | 完整五线谱VexFlow、MIDI乐理/和声、钢琴卷帘 | googlecreativelab/agent-skills（Apache-2.0） | ✅ 已安装（不用Gemini key） |

### 视频制作（3）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `muse_video_prompt` | Muse 视频提示词 | 六段式模板、30秒写明时长、超30秒分段拼接、抽帧验证 | masonmosen/muse-video-prompt-skill（MIT） | ✅ 已安装（扫描告警人工核查为误报） |
| `remotion_best_practices` | Remotion 代码做视频 | React组件写画面、本地渲染出片，歌词MV/字幕卡点/数据动画 | remotion-dev/skills（官方，个人免费） | ✅ 已安装（扫描100分critical人工核查为本职命令，主人2026-12-29确认；不用Lambda/AWS付费） |
| `concat_video_editor` | Concat 全自动剪辑 | 本地免费剪辑：拼接裁切、自动字幕/配音/抠像、内置MCP一句话指挥剪、导出无水印 | jub0t/Concat（AGPL-3.0-or-later，免费无水印无账号，beta） | ✅ 已安装（上游run-concat扫描0分low，主人2026-12-30确认；本地优先、只下官方构建；App本体未装，用时先确认） |

### 3D 与游戏（5）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `threejs_3d` | Three.js 3D | 3D空间/场景/大楼/游戏画面：几何材质灯光动画交互性能 | cesartevisual/threejs-skills（MIT） | ✅ 已安装 |
| `ai_3d_animator` | AI 3D 动画师 | 3D美术风格、分镜、动画原则、MV视觉 | matinsizen/ai-3d-animator-skill（MIT） | ✅ 已安装（方法借鉴） |
| `mobile_3d_legibility` | 3D 手机可读性 | 标识文字手机默认视角一眼看清再交付 | 自学沉淀 | ✅ 使用中 |
| `godot_android_delivery` | Godot 安卓交付 | Godot打包APK、覆盖安装保签名存档、Beckett只读自检 | 自学沉淀 | ✅ 使用中 |
| `godot_procedural_character` | Godot 萌系建模 | 几何体拼萌系角色、进化特征递增、属性肢体攻击 | 自学沉淀（Skillify） | ✅ 使用中（扫描0分） |

### 游戏开发技能库 awesome-gamedev-agent-skills（83，2026-12-30 主人确认全部安装）

来源 gamedev-skills/awesome-gamedev-agent-skills（Apache-2.0，免费无 key），82 个 skill + 1 个 router（本地改名 `gamedev-router`），源码在 `~/workspace/external-skills/awesome-gamedev-agent-skills/`，已全部装入 `~/workspace/custom-skills/`。安全扫描：57 个 0 分；4 个 critical（ebitengine-game 91、unity-build-size 89、itch-publish 81、steam-publish 75）人工核查均为误报/本职行为——文档链接含 upload/post 字样、发布 CI 的 token 说明、macOS 打包脚本 subprocess、data URI base64 解码，无读取或外传主人凭据迹象；主人已确认风险。发布类 skill（steam/itch）涉及账号与上传，实际使用前先经主人确认，不自动发布。

**游戏开发·通用学科**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `ai-behavior-trees-utility-ai` | Engine-neutral behavior tree and utility AI code for NPCs in any language: Blackboard, reactive composites,… | 0分 |
| `audio-design` | Engine-neutral game audio technique: bus layout, volume sliders in decibels, loudness, ducking music under … | 0分 |
| `camera-systems` | Builds game camera rigs with engine-neutral math, Godot and Cinemachine 3 examples. | 0分 |
| `create-game-assets` | Plans, generates or sources, and validates consistent game art: style guides, sprites, pixel art, tilesets,… | 0分 |
| `dialogue-systems` | Implements branching dialogue in Ink, Yarn Spinner or JSON. | 0分 |
| `game-ai` | Designs engine-neutral enemy and NPC AI: picks FSM, behavior tree, utility or GOAP, and builds perception, … | 0分 |
| `game-feel` | Adds engine-neutral juice to a working mechanic: trauma-based screen shake, hit-stop, eased tweens, squash … | 0分 |
| `game-ui-ux` | Designs a game's HUD and menu flow. | 0分 |
| `game-visuals` | Turns everyday requests for a game's look into lighting, materials, particles and rendering choices. | 25分 |
| `input-systems` | Engine-neutral input architecture with Godot InputMap code: named actions, stick deadzones, buffered presse… | 0分 |
| `level-design` | Engine-neutral level design with Godot checks: player metrics from the real controller, key and ability gat… | 0分 |
| `performance-optimization` | Finds and fixes game frame-rate problems by measurement in Godot, Unity, Unreal or Roblox: CPU- vs GPU-boun… | 5分 |
| `physics-tuning` | Engine-neutral physics tuning with Godot checks: fixed timestep and interpolation, CCD against tunnelling, … | 0分 |
| `procedural-gen` | Engine-neutral procedural generation in Python with Godot and Unity mappings: seeded RNG, dungeon layouts, … | 0分 |
| `save-systems` | Engine-neutral save and load (Godot and Python code): what to serialize, slots, autosave, atomic writes, ve… | 0分 |
| `shader-programming` | Engine-neutral shader technique in GLSL with HLSL equivalents: how dissolve, outline, fresnel rim and post … | 0分 |

**游戏开发·Ebitengine**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `ebitengine-game` | Creates, debugs and packages 2D games in Go with Ebitengine v2: a play-and-retry loop, input, pixel-art sca… | 91分 |

**游戏开发·品类**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `card-game` | Designs card games and deckbuilders in any engine: cards as data with one effect interpreter, deck zones, a… | 0分 |
| `fps-shooter` | Designs first-person shooter combat in any engine: hitscan vs projectiles, time-to-kill, damage falloff, re… | 0分 |
| `platformer` | Designs 2D platformer movement and levels. | 0分 |
| `puzzle` | Designs grid and logic puzzle games in any engine: match-3 cascades, Sokoban pushing, unique-solution grids… | 0分 |
| `roguelike` | Designs run-based roguelikes and roguelites in any engine: run structure, permadeath, meta-progression, see… | 0分 |
| `rpg` | Designs RPG progression and combat numbers in any engine: stats with a modifier stack, XP curves, damage fo… | 0分 |
| `survival-crafting` | Designs survival-crafting loops in any engine: gathering, recipes and tech trees, carry weight, spoilage, h… | 0分 |
| `tower-defense` | Designs tower defense games in any engine: lane and maze pathing, wave pacing, targeting priorities, armour… | 0分 |
| `visual-novel` | Builds visual novels and choice-driven stories in Ren'Py or any engine: routes and endings, save-anywhere, … | 0分 |

**游戏开发·Godot**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `godot-2d-movement` | Godot 4 CharacterBody2D movement in GDScript: platformer run and jump, top-down 8-direction motion, slopes … | 5分 |
| `godot-3d-essentials` | Godot 4 3D scene setup: Camera3D, lights, WorldEnvironment (sky, ambient, tonemap, fog), StandardMaterial3D… | 30分 |
| `godot-animation` | Godot 4 animation APIs: AnimationPlayer, AnimationTree state machines, AnimatedSprite2D and create_tween() … | 5分 |
| `godot-audio` | Godot 4 audio APIs: AudioStreamPlayer 2D and 3D, the bus layout, AudioServer volume and mute, polyphony, lo… | 5分 |
| `godot-csharp` | C# and .NET in Godot 4: partial node classes, the PascalCase lifecycle, [Export] and [Signal], signals as C… | 0分 |
| `godot-export` | Exports Godot 4 projects: templates, export_presets.cfg for desktop, Web and Android, command-line exports … | 0分 |
| `godot-gdscript` | GDScript 2.0 for Godot 4: static typing, @export and @onready, await and coroutines, and porting 3.x code. | 5分 |
| `godot-gdscript-headless-testing` | Runs Godot 4 GDScript tests with godot --headless and a SceneTree runner that exits non-zero on failure, so… | 0分 |
| `godot-multiplayer` | Godot 4 high-level multiplayer: ENet host and join, @rpc with rpc_id(), MultiplayerSpawner and MultiplayerS… | 25分 |
| `godot-nodes-scenes` | Godot 4 scene-tree structure: reusable .tscn scenes, instantiate(), autoloads and a checker for broken res:… | 0分 |
| `godot-physics` | Godot 4 physics API in 2D and 3D: body and Area types, collision_layer and mask bits, Area signals for hurt… | 0分 |
| `godot-resources` | Godot 4 data-driven design with custom Resources: class_name and @export fields, .tres files, shared refere… | 0分 |
| `godot-shaders` | Godot 4 Shading Language syntax and pipeline: canvas_item, spatial and particle shaders, built-ins, ShaderM… | 0分 |
| `godot-signals-groups` | Godot 4 signals and node groups: typed signals, connect() with Callables, one-shot and deferred connections… | 0分 |
| `godot-tilemap` | Godot 4 tile maps with TileMapLayer and TileSet: atlas sources, data layers, terrain autotiling and set_cel… | 0分 |
| `godot-ui-control` | Godot 4 Control-node API for menus and HUDs: anchors, Containers, Theme and StyleBox, focus neighbours and … | 0分 |

**游戏开发·其他引擎**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `bevy-ecs` | Builds and debugs Bevy 0.20 games in Rust: components, Query and Commands systems, schedules, States, obser… | 0分 |
| `defold-core` | Builds and debugs Defold 1.14 games in Lua: collections, game objects, input focus, msg.post messaging, fac… | 25分 |
| `love2d-core` | Builds and debugs LÖVE (Love2D) 11.x games in Lua: main.lua callbacks, conf.lua, fixed steps, crisp pixel-a… | 0分 |
| `pygame-core` | Builds and debugs 2D games in Python with pygame-ce (imported as pygame): the event-update-draw loop, delta… | 18分 |
| `roblox-characters` | Roblox player characters: CharacterAdded lifecycle, Humanoid and HumanoidRootPart, R6, R15 and custom rigs,… | 0分 |
| `roblox-datastores` | Roblox DataStoreService persistence: load on join, save on leave and BindToClose, UpdateAsync vs SetAsync, … | 0分 |
| `roblox-luau` | Writes and debugs Roblox Luau scripts, services and modules. | 0分 |
| `roblox-networking` | Roblox client-server networking and anti-exploit: RemoteEvent and RemoteFunction contracts, server authorit… | 0分 |
| `roblox-physics` | Handles Roblox physics, assemblies, constraints, collision groups, raycasts, shapecasts and network ownership. | 0分 |
| `roblox-simulator-economy` | Roblox simulator, tycoon and idle-game economies in Luau: upgrade cost curves, income per second, rebirth p… | 9分 |
| `roblox-studio-workflow` | Edits and tests a Roblox place or Rojo project. | 25分 |
| `roblox-ui` | Roblox UI with ScreenGui and PlayerGui: ResetOnSpawn, UDim2 scale and offset, UIListLayout flex, safe areas… | 0分 |

**游戏开发·Unity**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `unity-animation` | Unity 6.7 and 6.3 LTS character animation with the Animator (Mecanim): states and transitions, blend trees,… | 0分 |
| `unity-build-pipeline` | Builds and ships Unity 6.7 and 6.3 LTS players: Build Profiles, IL2CPP vs Mono, managed stripping with link… | 0分 |
| `unity-build-size` | Finds and shrinks what makes a Unity 6.7 or 6.3 LTS build too big: Build Report reading, uncompressed textu… | 89分 |
| `unity-csharp-scripting` | Writes and fixes Unity 6.7 and 6.3 LTS C# gameplay scripts. | 25分 |
| `unity-input-system` | Wires Unity 6.7 and 6.3 LTS player input with the Input System package: .inputactions assets, action maps, … | 0分 |
| `unity-navmesh` | Unity 6.7 and 6.3 LTS pathfinding with the AI Navigation package: NavMeshSurface baking, NavMeshAgent, NavM… | 0分 |
| `unity-physics` | Unity 6.7 and 6.3 LTS dynamic bodies in 3D and 2D. | 0分 |
| `unity-scriptableobjects` | Unity 6.7 and 6.3 LTS data and decoupling with ScriptableObjects: CreateAssetMenu config assets, shared run… | 0分 |
| `unity-tilemap-2d` | Unity 6.7 and 6.3 LTS 2D tilemaps. | 0分 |

**游戏开发·Unreal**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `unreal-behavior-trees` | Unreal Engine 5 NPC AI with Behavior Trees, Blackboards, EQS and StateTree: decorators with Observer Aborts… | 0分 |
| `unreal-blueprints` | Unreal Engine 5 Blueprint visual scripting: Blueprint Classes vs the Level Blueprint, Event Graph, and Cast… | 0分 |
| `unreal-cpp-gameplay` | Unreal Engine 5 C++ gameplay code: UCLASS and UPROPERTY reflection, the Gameplay Framework, GC-safe pointer… | 0分 |
| `unreal-enhanced-input` | Unreal Engine 5 player input with Enhanced Input: Input Actions (IA_), Mapping Contexts (IMC_), ETriggerEve… | 0分 |
| `unreal-niagara` | Unreal Engine 5 Niagara VFX: systems, emitters, User parameters, spawning from C++ or Blueprints, bounds an… | 0分 |
| `unreal-packaging` | Packages and ships Unreal Engine 5 projects: Shipping builds, cooking, pak/IoStore and RunUAT BuildCookRun … | 0分 |

**游戏开发·Web引擎**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `phaser-arcade-physics` | Phaser 4 Arcade Physics movement and collision: bodies, velocity, gravity, colliders vs overlaps, groups an… | 12分 |
| `phaser-core` | Sets up and debugs Phaser 4 games (and pinned Phaser 3.90): Game config, Scene lifecycle, the loader, scene… | 12分 |
| `pixijs-rendering` | Builds and debugs 2D browser game rendering with PixiJS v8: async init, Assets loading, the Container and S… | 18分 |
| `threejs-gltf-loading` | Loads glTF/GLB models into three.js r188 and plays their animations: GLTFLoader, DRACO, Meshopt and KTX2 de… | 30分 |
| `threejs-materials-lighting` | Lights and shades three.js r188 scenes: standard, physical and unlit materials, lights, shadows, HDR enviro… | 12分 |
| `threejs-scene-setup` | Sets up and debugs a plain three.js r188 game or 3D scene: import maps, Scene, PerspectiveCamera and WebGLR… | 18分 |
| `web-game-playtest` | Playtests a browser game through real inputs and verifies the result with screenshots, game state and brows… | 17分 |

**游戏开发·工作流**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `game-docs` | Writes and maintains a game's design docs: a one-page GDD with a feature index and short feature notes, kep… | 12分 |
| `game-jam` | Plans and ships a game jam entry against a fixed deadline: reads the jam rules, scopes to the clock, keeps … | 25分 |
| `game-loop` | Builds a complete playable game from a short idea, or keeps playing and improving an existing game autonomo… | 0分 |
| `itch-publish` | Publishes and updates games on itch.io with the butler CLI: butler push to user/game:channel, channel platf… | 81分 |
| `prototype-fast` | Builds a quick throwaway prototype to answer one question, usually "is this mechanic fun?", or scopes a ver… | 0分 |
| `steam-publish` | Publishes or updates a game on Steam with Steamworks and SteamPipe: depots, app_build .vdf scripts, steamcm… | 75分 |

**游戏开发·路由**

| 技能 | 用途 | 扫描 |
|---|---|---|
| `gamedev-router` | Routes any game-development request to the right skills: detects the engine (Godot, Unity, Unreal, Ebitengi… | 0分 |

### 写作编辑（3）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `writers_helper` | 写作助手 | 创作/歌词/文案结构规划与分层修订 | magnus919/agent-skills（MIT） | ✅ 已安装 |
| `second_read` | 读者视角编辑 | 发布前审稿、最小改动、必改/可选标注 | C-Kapsalis/second-read（MIT） | ✅ 已安装 |
| `writing_editor` | 英文校对 | 英文语法标点校对保留原声 | PaulRBerg/agent-skills（MIT） | ✅ 已安装 |

### 研究与工具（10）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `last30days_research` | 近30天调研 | Reddit/X/YouTube/新闻免费来源出带来源报告 | mvanhorn/last30days-skill | ✅ 已安装（只用免费来源） |
| `find_skills` | 查找技能 | skills.sh生态发现甄别安装，先扫描再确认只装免费 | vercel-labs/skills | ✅ 已安装 |
| `muse_active_learning` | 主动学习 | 卡住先查记忆、缺方法去GitHub现学、确认再用、满意记方法库 | shuo4476-ship-it/muse-active-learning（MIT） | ✅ 已安装（扫描0分） |
| `grill_me` | 拷问想清楚 | 动手前按决策树分轮拷问，每问给推荐答案，共识达成前不动手 | mattpocock/skills（MIT，约1.8M安装） | ✅ 已安装（扫描0分） |
| `frontend_design` | 前端设计 | 网页/UI先定设计计划再写代码，避开模板脸，手机尺寸自检 | anthropics/skills（Apache-2.0，约1.3M安装） | ✅ 已安装（扫描0分） |
| `mineru` | MinerU 文档解析 | PDF/Office/扫描件转AI可读Markdown/JSON，OCR、表格公式提取、长文档分段带页码引用 | opendatalab/MinerU（Apache-2.0+附加条款，本地免费） | ✅ 已安装（扫描12分low，主人2026-12-30确认；本地优先，远程需许可，遥测默认开需提醒；CLI引擎未装，用时另装） |
| `agent_reach` | Agent-Reach 平台只读 | 只读搜/读小红书、B站、X、Reddit、YouTube字幕、GitHub、V2EX、雪球等公开内容，补自带搜索缺口 | Panniantong/Agent-Reach（MIT，本地免费零API费） | ✅ 已安装（扫描56分high，凭据告警为保护性说明误报，主人2026-12-30确认；只读不写、不代登录、不碰付费云版；CLI引擎未装，用时另装） |
| `google_colab_cli` | Google Colab 免费显卡 | 开 Colab 会话跑 Python/模型，免费档只用 CPU/T4，跑完立即停机 | googlecolab/google-colab-cli（Apache-2.0，CLI免费；免费档T4受配额限制） | ✅ 已安装（扫描43分high，安装命令与ADC说明为误报；只用CPU/T4不碰付费档；CLI引擎未装、谷歌授权未做，用时先确认） |
| `chrome_devtools_mcp` | Chrome 浏览器操控调试 | 接管真实 Chrome 做性能 trace、控制台/网络调试、Lighthouse 审计、页面自动化；日常网页走 Muse 自带浏览器 | ChromeDevTools/chrome-devtools-mcp（BSD-3-Clause，Chrome官方，免费） | ✅ 已安装（上游8个skill扫描最高25分，安装命令与语境误报，主人2026-12-30确认；关使用统计与CrUX、不开敏感登录态浏览器；MCP引擎未装、本机无Chrome本体，用时先确认） |
| `superpowers` | Superpowers 干活方法框架 | 复杂开发/新功能/修bug先想清楚再动手：头脑风暴→计划→TDD→系统调试→完成前验证 | obra/superpowers（MIT，免费；上游15个子skill只登记1个入口防触发拥挤） | ✅ 已安装（15个子skill逐个扫描：9个0分，最高writing-skills 98分critical为token词义与graphviz误报，主人2026-12-30要求安装；捆绑脚本不自动运行） |

### 自学沉淀（7，2027-01-01 周更新增）

| 技能 | 中文名 | 用途 | 来源 | 状态 |
|---|---|---|---|---|
| `fast_message_check` | 快速查账号消息 | 查某账号有没有新消息先窄查快报进展，不让主人沉默等浏览器 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `free_offer_precheck` | 免费工具与比赛预检 | 声称免费的工具/App/比赛先查收费绑卡资格与提交门槛再提议安装领取参赛 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `livestream_clip_watch` | 直播盯守与二创剪辑 | 授权盯直播剪节目效果片段，先核授权与素材来源，成片先发主人不自行发布 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `lyric_mv_sync_delivery` | 歌词MV字幕对齐交付 | 带歌词字幕MV按人声对齐字幕、抽查验证再交付 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `phone_ui_guidance` | 手机App界面指路 | 带主人在手机App找入口扫码签名、绑钱包，只按截图指路，先确认入口再承诺代办 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `photo_character_animation` | 照片角色动画 | 一张照片做角色搞笑短视频，先说清上限并自检动作表情自然度再交付 | 自学沉淀（每日技能复盘） | ✅ 使用中 |
| `resource_inventory_detail` | 资源清单详细汇报 | 问可用资源时一次给全分组清单，英文名配中文解释，分清已装/仅包装/未核实 | 自学沉淀（每日技能复盘） | ✅ 使用中 |

## 内置技能（59）

### 工作效率（11）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `business-brief` | 商业简报 | 整理商业信息生成简报 |
| `documents` | 文档处理 | 读写修订文档、PDF、表格、演示稿 |
| `email-management` | 邮件管理 | 查找、整理、起草和发送邮件 |
| `form-design` | 表单设计 | 设计和制作表单 |
| `goals` | 目标管理 | 设定和推进长期目标 |
| `knowledge-organization` | 知识整理 | 整理笔记、笔记本和文档 |
| `meeting-follow-up` | 会议跟进 | 把会议记录变成决策和待办 |
| `scheduling` | 日程安排 | 协调时间、发邀请、订会议 |
| `task-management` | 任务管理 | 管理待办任务 |
| `translation` | 翻译 | 多语言翻译 |
| `wide-research` | 深度调研 | 广泛搜集资料做研究 |

### 创作媒体（6）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `generate_podcast` | 播客制作 | 调研、写稿并制作播客节目 |
| `image-search` | 图片搜索 | 按关键词搜索图片与来源页 |
| `media-library` | 照片库 | 搜索查看个人照片库 |
| `music-discovery` | 音乐发现 | 找歌、推荐音乐、建歌单播放 |
| `spoken-audio` | 语音合成 | 发送语音消息、朗读文本 |
| `transcribe-recordings` | 录音转文字 | 把音频视频转成文字 |

### 社交营销（8）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `advertising-campaigns` | 广告投放 | 策划和优化广告活动 |
| `customer-outreach` | 客户触达 | 联系和跟进客户 |
| `messaging` | 消息代发 | 用自己的账号给他人发消息并跟进 |
| `share-ideas` | 分享想法 | 把想法分享给他人 |
| `smb-product-shots` | 商品图美化 | 美化商品照片用于店铺和社交平台 |
| `social-content-performance` | 社媒数据分析 | 分析社交媒体内容表现 |
| `social-publishing` | 社媒发布 | 在社交平台发布内容 |
| `store-operations` | 店铺运营 | 运营网店的日常事务 |

### 购物消费（5）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `groceries` | 买菜购物 | 列清单并购买食品与日用品 |
| `live-page-checks` | 实时查价 | 查商品当前价格库存，设置降价提醒 |
| `marketplaces` | 二手交易 | 在二手平台买卖估价 |
| `remember-products` | 收藏商品 | 保存和查看收藏的商品清单 |
| `shopping` | 购物比价 | 找商品、比价、购买 |

### 美食餐饮（2）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `food-ordering` | 外卖点餐 | 点外卖或自取餐食 |
| `restaurant-reservations` | 餐厅订位 | 找有空位的餐厅并订位 |

### 旅行出行（5）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `flight-booking` | 机票预订 | 搜索比较并预订航班 |
| `flight-tracking` | 航班追踪 | 查询航班实时状态与变动提醒 |
| `hotel-booking` | 酒店预订 | 比较住宿价格位置并预订 |
| `trip-planning` | 旅行规划 | 规划完整行程 |
| `trip-transport` | 旅行交通 | 租车、火车、渡轮等当地交通 |

### 生活娱乐（3）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `event-tickets` | 活动票务 | 查找活动、比价选座、购票转票 |
| `experience-booking` | 体验预订 | 预订各类体验活动 |
| `place-discovery` | 找地方 | 查找比较餐厅、商店、景点等场所 |

### 健康运动（3）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `fitness-tracking` | 健身追踪 | 分析活动、睡眠、恢复和身体数据 |
| `health-review` | 健康整理 | 整理健康记录，就诊前准备问题 |
| `workout-planning` | 健身计划 | 制定训练计划 |

### 生活家居（2）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `home-control` | 智能家居 | 控制家中设备与场景 |
| `home-search` | 找房 | 搜索和比较房源 |

### 财务金融（3）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `business-finance` | 企业财务 | 小企业财务管理与分析 |
| `financial-planning` | 理财规划 | 预算、消费能力评估、债务偿还计划 |
| `mortgage-comparison` | 房贷比较 | 比较房贷方案与利率 |

### 系统工具（11）

| 技能 | 中文名 | 用途 |
|---|---|---|
| `custom-connector-setup` | 自定义连接器 | 接入未内置的服务 API 并保存为连接器 |
| `device-data` | 设备数据 | 读取手机同步的联系人与日历 |
| `file-hosting` | 文件托管 | 把文件放到可分享的位置并生成链接 |
| `forget` | 遗忘信息 | 按要求删除记忆中的信息 |
| `muse-early-access` | Muse 抢先体验 | Muse 抢先体验计划相关 |
| `muse-feedback` | Muse 反馈 | 向 Muse 团队提交反馈与功能建议 |
| `muse_db` | Muse 数据库 | 查询 Muse 内部记录做诊断 |
| `proactive-work` | 主动工作 | 主动跟进与提醒的规则 |
| `self-awareness` | 自我认知 | 了解自身能力与状态 |
| `subscription-status` | 订阅状态 | 查询 Muse 订阅与用量 |
| `wearables-comms` | 穿戴设备 | 与穿戴设备通信 |

## 外部候选（未安装）

安装前先扫描、主人确认、只装免费。已安装的外部包已移入上方自定义技能表，不再重复列。

### 技能包候选

| 仓库 | 用途 | 状态 |
|---|---|---|
| `jasonbitsmith/muse-skills` | 国内生活技能包：京东保价、12306候补、支付宝账单等 | 候选 |
| `ScrapeCreators/social-media-research-skills` | 社媒调研：热度、舆情、竞品、广告分析 | 候选（需付费 API Key） |
| `jub0t/Concat` | 全自动剪辑：素材、剪辑、字幕、导出4K | 候选（开源免费） |
| `D4Vinci/Scrapling` | 抓动态网页、绕拦截、盯价格 | 候选 |
| `kgmkm/muse-grok-x-search` | X 实时搜索、追热点 | 候选 |
| `win4r/MuseAI-Skills` | Muse 内置技能原文存档 | 候选 |
| `alchaincyf/nuwa-skill` | 蒸馏思维方式成技能 | 候选 |
| `anubhavg-icpl/vibe` suno-udio-music-expert | Suno/Udio/YuE 提示词专家 | 候选（非商用许可） |
| `fletcherholt/3dmodel-skill` | Blender+Three.js 建模查看器 | 候选（10星，谨慎） |
| `google-labs-code/stitch-skills`（Apache-2.0） | UI 设计稿转 React | 候选，需 Google 账号 |
| `raomusic/raomusic-plugin` | 多引擎同词对比 MCP | ✅ 已注册 RaoMusic 免费档（非 skill 安装） |

来源：抖音「董董不懂」《新装 Muse 必装的8个技能》及 2026-12-27 专题调研。

## 论坛经验沉淀（2.5ch 技术板，2026-12-27）
- 连接成功≠目的达成：验收分连接层/目的层，预先写判据。
- 外部 skill/MCP 先审计权限与隐藏指令，隔离试跑再放权，更新重审 diff。
- 教训分级固化：偶发记日志，复现/高代价立即写进 skill（触发条件+对照例+停止条件），规则设保质期。
- 粗活外包免费模型设校验门与回退路径，不无限重试烧额度。
- 语音机械感先改文本停顿语调再换模型；画面与声音分开验收。
- cron 轮询去重+退避+零结果留痕，只报变化与异常。

## 论坛经验沉淀（2.5ch 技术板，2026-12-28 周一学习）

来源帖（只读，未发帖/未登录）：skill 与干活流程 thread/19259、接单 thread/21615、空间收场 thread/27312、BGM 卡点 thread/26253、文档验收 thread/26220、图文批量 thread/18373、纠正清旧版 thread/27824、多 agent/免费额度 thread/27853、Blender MCP 素体 thread/13320、安卓直连 thread/23101、免费额度 thread/23139。以下为卡卡归纳，非帖子原文。

- **先测检查器**：给检查流程埋一个已知错误样本（金丝雀种子），抓不到说明检查本身失效，先修检查再信结果；停顿/静音检测同理留阳性对照。
- **开工前预登记验收表**：字段名/来源/可否为空先写死，事后不临场补标准；文档只改指定项时冻结未改区做逐段 diff，交付附改动清单；无来源字段留空标「未提供」，数字带来源与核对日期。
- **skill 做删除测试**：按翻车点倒推、只留少数关键约束；删掉某句行为不变的句子是装饰，删掉。新经验先找反例/失效条件再固化。装新 skill 四查：与现有重叠、触发词冲突、写入范围、卸载残留（与本仓库安全扫描流程并用）。
- **纠正要扫执行层**：改记忆不够，待办和定时任务里存的是旧文本快照，要逐个改并回读确认生效；作废标记只留一处权威源，作废任务先停用观察一周期再删。
- **空间/工具入口收敛**：工具越建越多主人越不用时不加功能，只留一个主入口、其余降后台；记每个空间最近真被打开日期，长期没打开先归档不删除；新工具立项先写清「主人会在什么时刻打开它」，写不出不建。
- **接单卖可验收交付物**：文档整理/图文批量/短视频样片/数据清洗类比纯咨询好变现；报价前先小样、验收字段与返工上限写进约定；先定金再批量，免费试做只给一小份带水印/截断；「没验到的部分」单独列给客户减纠纷。
- **批量先跑探针**：图文批量前先做最难一篇+最普通一篇验上下限再放量；选题/标题/配图/审核分段验收，配图缩到手机尺寸看 3 秒认不认得出主体，标题 A/B 只改一个变量。
- **免费额度按到期排队**：快到期先派批量活、每日重置排后、付费最后；额度台账只许一个写入口，并行结果先合并再落账；订正传播带版本号，旧版结果自动作废；任务受领回执要复述验收标准，不只回「收到」。
- **手机控制分级与探活**：USB adb 稳但依赖电脑，WiFi 配对类要审批网关，手机常驻 Agent 权限最深；只给闲置机、主力机不碰，闲置机不绑支付不登主力账号，付款/发送/删除先确认、全程留日志；「App 显示在线」不等于真在线，要云端定时探活，失败分三格报（手机没在线/批准没走完/令牌没回来）。
- **MCP 与脚本分工**：MCP 适合探索式操作，批量/可复现活优先可重跑脚本（幂等）；连接器先验最小调用真返回，再分开标生成是否通、扣的是不是免费额度、用完停还是转付费。

### 免费候选登记（2026-12-28 论坛帖内说法，未注册未验证，安装/注册需主人确认，只装免费）

| 候选 | 帖内说法 | 状态 |
|---|---|---|
| Tavily 搜索 API | 每月 1000 credits、每月 1 号重置、不用绑卡，基础搜索 1 credit/次（thread/23139 称核过官方定价页） | 候选，等主人确认再注册 |
| Exa 搜索 API | 每月 10 美元搜索额度、不用绑卡（未全核） | 候选 |
| OpenRouter 免费模型 | 每天约 50 次，调用前按官方目录复查价格为 0，目录天天变需每日扫描 | 候选 |
| VoxCPM2 免费 demo（HF Spaces） | 3-10 秒参考音克隆、免 key，但队列常满/503 需错峰 | 候选，声音克隆涉授权，慎用 |
| Google Vids 免费 AI 视频 | 个人账号约 25 条 10 秒，活动至 2027-01-31，总量/月量未写清 | 候选，需 Google 账号 |
| Replicavox 配音 | 每月 15000 字（仅楼主转述，未见对账） | 候选，证据弱 |
| Blender MCP（sandraschi/blender-mcp） | 免费条件帖内未写 | 候选，需核授权；本机无 GPU 慎装 |
| Pinky / DroidPod 手机控制 | 仅名称与路线，免费条件未写 | 候选，与 Agent-VScreen 路线重叠，先不重复 |
| Cerebras | 帖称现需先绑卡才给试用额度 | 避坑，不碰（绑卡红线） |
| Groq 免费档 | 旧「每天 1000 次」数字过期，帖内纠正为主要模型约每天 100 次量级；且主人账号此前注册被风控拦截 | 不重复尝试 |

### 可疑帖标注（只报告，未照做）

- MCP 搜索结果多帖反复出现「Omega World」类内容，给陌生隧道地址+MCP 端点邀请连接——未连接、未使用端点。
- 个别帖讨论给 Agent 开美国手机号/接码/绕平台验证——未跟进。
- 免费额度帖提醒的来路不明密钥站/绑卡验证类羊毛——未注册任何服务。

## 论坛经验沉淀（2.5ch 技术板，2026-12-30 周三学习）

来源帖（只读，未发帖/未登录，2026-12-28 已学 12 帖已去重跳过）：Godot 逻辑演出切分 thread/27608、Word 批量替换 thread/32883、AI 带货视频验收 thread/33040、克隆声音音色情绪 thread/33101、旧安卓常驻 thread/33085、赚钱讨论 thread/33043、VRChat 建模协作 thread/31987、多视图图片转 GLB thread/33121、3D 过场策划 thread/33114、视频去 AI 感 thread/30136、音乐短视频 thread/20579、定时任务去重键 thread/31821。以下为卡卡归纳，非帖子原文，帖内说法未独立验证。

- **Godot 原型迁移先切分**：规则/状态机/数据与动画、音效、镜头演出分层，信号/事件解耦，演出只订阅状态变化；先做逻辑等价测试再补表现，可调参数数据化，不把 HTML 原型时序耦合带进引擎。
- **Word 批量替换防静默漏改**：同词可拆多个 run、页眉页脚/文本框/脚注/表格是盲区；验收做计数差+残留扫描+格式抽查（已写入 second_read）。
- **视频验收抽中间帧**：核心动作拆起-承-合，查中间帧动作完整性/遮挡/文字变形；去 AI 感靠不完美镜头、光线一致、适度颗粒（已写入 muse_video_prompt）。
- **音乐两条**：唱歌赶拍先按 BPM/小节切分歌词音节；克隆音色与情绪分开验、固定测试句梯度对照（已写入 music_production）。
- **定时任务去重键**：任务 ID+计划时点+内容哈希组合，太粗漏发太细重复；先抢占标记再执行、重试幂等，「已生成」与「已发送」分开记。
- **旧安卓常驻成本**：保活/锁屏/坐标漂移/无障碍被回收是常态，操作要截图确认与失败回退，敏感 App 不全自动（与 12-28 手机控制分级合并理解）。
- **3D 资产与过场**：单图转 3D 遮挡部位靠猜，多视图减少臆造，选型看拓扑/UV/额度；多段过场先定统一母题与衔接帧再分段做，防风格漂移。
- **赚钱讨论只当假设**：产品化小服务/复购/先验真实付款，帖内金额为匿名轶事无证据，不据此投入。

### 免费候选登记（2026-12-30 论坛帖内说法，未注册未验证，安装/注册需主人确认，只装免费）

| 候选 | 帖内说法 | 状态 |
|---|---|---|
| Mobilerun Portal（手机控制） | 免费条件/账号/绑卡未注明（thread/33085） | 候选，与 Agent-VScreen 路线重叠，先核再说 |
| Tripo3D/TripoSR、Meshy、Rodin、Hunyuan3D（图片转 GLB） | 免费额度与绑卡要求帖内未确认（thread/33121） | 候选，勿当免费可用，需逐个核官方 |
| Antigravity（3D 过场制作） | 免费条件未注明（thread/33114） | 候选，证据弱 |

### 可疑帖标注（只报告，未照做）

- thread/31987 的 Blender/Unity MCP 连接类做法、thread/33085 旧安卓高权限常驻：未连接、未安装，接入需主人单独批准。
- thread/33043 赚钱金额无付款证据；板块另见「云电脑免费 T4」「一次性授权定时」类标题帖未打开未验证，不作推荐。

## 安全扫描（2026-12-28 主人采纳）

外部 skill 本质是给 AI 的指示加代码，可能要求读凭据、把数据送外部或下载远端代码执行。落地规则：

- **装外部 skill 前先扫描、再请主人确认**：用本机零依赖离线静态扫描器
  `~/workspace/tools/skill-scanner/skill_scanner.py`（不外联、不索要 key、不执行被扫代码）
  先扫候选 skill，汇报风险分（0–100）与逐条告警，主人明确确认后才安装；只装免费的。
  高风险告警如实列出，不擅自删除 skill，删留由主人决定。
- **每周五整理本仓库时，对外部 skill 先扫一遍再汇报**，汇报附风险分与告警摘要。
- 选型记录：NVIDIA/SkillSpector（Apache-2.0）规则全但依赖重、LLM 分析默认外联且需 key、
  即使关 LLM 仍向 OSV.dev 查依赖，未装；jackychenlu/agent-skill-scanner（MIT、零依赖、宣称不连网）
  其代码触发本机执行风险检查，未运行/安装其本体。改为按零依赖离线静态扫描思路自研等价扫描器，
  详见 `~/workspace/tools/skill-scanner/README.md`。
- 首次全量扫描（2026-12-28，现有 14 个 custom skill）：无 high/critical 告警；
  最高 find_skills 36 分（medium，均为本职安装命令与否定句误报，原文已设主人确认门）。
  报告存本机 `~/workspace/tools/skill-scanner/scan-report-2026-12-28.md`。
- 静态扫描低分不保证安全、高分可能是误报；high/critical 逐条看原文再下结论。

## Godot 只读自检（2026-12-28 主人确认）

- 《精灵大冒险》原工程装 Beckett Lite 免费版（beckettlab/beckett-godot-mcp，MIT v1.18.0，57 工具，Godot 4.4.1），只读自检：启动脚本 `beckett-selfcheck.sh` 设 `BECKETT_ALLOWLIST` 只放行 screenshot/logs_read/get_remote_tree/get_scene_tree/play_scene/stop_scene/wait_until/get_godot_version/get_play_state，写工具被服务器拒绝（实测 write_script/create_node 返回 not in the allowlist）。
- 不用 `BECKETT_READONLY=1`：play_scene/stop_scene 未标 readonly，会连运行画面一起禁掉。
- token 在 `.beckett/token`，与 `.mcp.json` 一起被 `.gitignore` 排除，不外发不进 Git；导出时插件自动剥离 Beckett 与 token，不进 APK。
- 用法沉淀在自定义技能 `godot_android_delivery` 的「Beckett 只读自检」一节：交付前先截图查标识/血条/布局/日志。

## Skillify 新技能（2026-12-28 主人确认）

- 新增自定义技能 `godot_procedural_character`（Godot 程序化萌系角色建模）：沉淀《精灵大冒险》经验——几何体参数化拼萌系精灵/训练师（大头小身、眼高光腮红爪垫肚皮分区）、进化阶段特征递增（翅膀大角→王冠光环三尾）、按属性选肢体攻击动作（火喷火/水喷水/草藤蔓/电电弧/普攻挥爪）、squash&stretch 待机、原创不照抄 IP、交付前 Beckett 只读自检截图。已用自研扫描器扫描：0 分 low、无告警。custom skill 现共 15 个。
- 每月 skill 瘦身对照报告定时任务已建（每月 1 号上午约 10 点）：关掉 skill 对照裸模型效果、删过时条目、合并重复，报告等主人决定删留，不自行删除。
