# 输入审计

- 工作目录: /app/comic-ai-stud/2d-comic-video-workflow-main
- 输入页面数: 3
- 输出 panel 数: 9
- 输出镜头数: 9
- panel pack: `project_output/panels/panel_pack.json`
- planner provider: mock
- planner fallback: no

| page | panels | shot_ids | status |
| --- | ---: | --- | --- |
| input/pages/page_001.png | 3 | shot_001, shot_002, shot_003 | accepted |
| input/pages/page_002.png | 3 | shot_004, shot_005, shot_006 | accepted |
| input/pages/page_003.png | 3 | shot_007, shot_008, shot_009 | accepted |

Panel 策略: T101 使用 deterministic sample grid 生成 `panel_pack` 与真实 PNG crop；如存在 `project_output/panels/panel_pack.manual.json`，PNG panel 会读取人工 bbox、reading_order、safe_frame 覆盖后重新裁切，非 PNG fallback 只支持整页 panel 并会忽略人工 bbox。

AI 编排策略: 默认使用 mock deterministic planner；设置 `MOTION_COMIC_PLANNER=codex_cli` 时通过本机 Codex CLI 只读调用生成 `analysis_plan.json`，再由 normalizer 写出可执行 `motion_plan.json v2` 和 `normalizer_report.json`。

分层策略: 自动分层暂未执行，v2 shot pipeline 继续写入 `defer_layer_refinement: true`，并以每个 panel crop 作为兼容源图。
