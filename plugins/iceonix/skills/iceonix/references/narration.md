# 口播稿与开拍

把项目里已经聊定的口播脚本写入项目文稿，交给用户在 Mac 上用冰爪提词器拍摄。本章不自动触发录制或发布。

## 写成项目口播稿

1. 读当前项目文稿和用户本轮明确 `@` 的资料；人设沿用你自己的设定。
2. `get_project` 取项目 `revision`，看项目里是否已有 `narration` 文稿。
3. 没有：`create_project_document`，`role=narration`，`content` 为完整口播脚本。
4. 已有：`get_project_document` 读最新 `documentRevision`，再 `update_project_document` 更新原文。**不要新建第二份 narration**，多份口播稿会让提词器要求用户手动选稿。
5. 只回报「口播稿已写入项目」和标题，并提示：在冰爪项目文稿上右键「开拍」，就会带提词器倒计时录制。不要触发录制或发布。

## 边界

- 项目文稿只通过 `create_project_document` / `update_project_document` 写入，不要用 shell 或 `write_file` 直接改项目文档。
- 没有工具能指定提词稿或启动录制，开拍必须由用户在冰爪里点击：这是屏幕、摄像头和麦克风授权的边界。
