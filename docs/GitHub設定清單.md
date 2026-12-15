# GitHub 設定清單（維護者手動）

這份清單是程式碼沒辦法代做的設定。三個 repo 的目標不同，保護強度也不同：

> 2026-12-16 現況：A／B／C／H 已開啟 Private vulnerability reporting、Dependabot alerts 與 security updates；四個 repo 的 `main` 已設 branch protection（required PR、approvals 0、required checks：`verify`／`test`／`validate`／`module-check`、禁止 force push／刪除、enforce admins）。以下保留為日後核對清單。

| Repo | 治理模式 | 外部 PR |
|---|---|---|
| `campus-toolkit`（A） | 封閉維護，只有信任團隊可 merge | 不接受；直接關閉 |
| `module-sdk`（B） | 封閉維護，只有信任團隊可 merge | 原則上不接受 |
| `campus-toolkit-marketplace`（C） | 公開招募＋邀請審核＋PR 審核，取得邀請的作者可投稿 | 取得邀請的作者可送 `experimental`，維護者審核後才合併 |

> 公開 repo **無法阻止別人按「New Pull Request」**；能控制的是「只有團隊能 merge」。
> 外部 PR 請直接關閉。C 採公開招募＋邀請審核：任何人都可開 issue 申請，取得邀請後才可送 PR；未取得邀請的投稿 PR 一律關閉，並回覆請先開 issue 申請。

## 零、已完成：清除誤推送 commit

1. ✅ 2026-11-30 GitHub Support 確認 `takan003/campus-toolkit` 的 `a528bff` 已無法以 SHA 開啟（ticket #4986249）。
1. ✅ `group01-hlgs/campus-toolkit` 已設為 private 或刪除，公開網址回 404。
1. 注意：不要從含舊歷史的本機副本把該 commit 再 push 回 GitHub。
1. 歷史步驟與英文範本見 [`GitHub_Support_清除誤推送commit.md`](./GitHub_Support_清除誤推送commit.md)。

## 一、A `campus-toolkit`

Settings → Branches → Add branch protection rule（`main`）：

- [ ] Require a pull request before merging
- [ ] Require approvals：1（單人維護期間可設 0；2026-12-16 目前設 0）
- [ ] Dismiss stale pull request approvals when new commits are pushed
- [ ] Require conversation resolution before merging
- [ ] Require status checks to pass：`verify`（workflow `CI` 的 job 名稱）
- [ ] Require branches to be up to date before merging
- [ ] Restrict who can push to matching branches：只選信任團隊
- [ ] Do not allow force pushes
- [ ] Do not allow deletions
- [ ] （選用）Require linear history

其他：

- [ ] Settings → General → Pull Requests：保持開啟（團隊需要 PR 審核）
- [ ] Settings → Actions → General → Workflow permissions：Read repository contents
- [ ] Settings → Actions → General → Fork pull request workflows：Require approval for first-time contributors
- [ ] Settings → Code security：啟用 Dependabot alerts／security updates
- [ ] Settings → Code security：啟用 Secret scanning 與 Push protection（公開 repo 建議全開）
- [ ] Settings → Code security：啟用 Private vulnerability reporting（對應 `SECURITY.md`）
- [ ] Settings → Tags／Rulesets：保護 `v*`，禁止刪除與強制移動
- [ ] `.github/pull_request_template.md` 已加入（外部 PR 會看到「請改為 fork」）

## 二、B `module-sdk`

Settings → Branches → `main`：

- [ ] Require a pull request before merging
- [ ] Require status checks：`test`（workflow `CI` 的 job 名稱）
- [ ] Restrict who can push：只選信任團隊
- [ ] Do not allow force pushes／deletions

其他：

- [ ] Settings → Actions → General → Workflow permissions：Read repository contents
- [ ] Settings → Actions → General → Fork pull request workflows：Require approval for first-time contributors
- [ ] Settings → Code security：啟用 Dependabot alerts／security updates
- [ ] Settings → Code security：啟用 Secret scanning 與 Push protection
- [ ] Settings → Code security：啟用 Private vulnerability reporting
- [ ] Settings → Tags／Rulesets：保護 `v1.*`

## 三、C `campus-toolkit-marketplace`

Settings → Branches → `main`：

- [ ] Require a pull request before merging
- [ ] Require approvals：1（單人維護期間可設 0；2026-12-16 目前設 0）
- [ ] Require status checks：`validate`（workflow `Validate marketplace index` 的 job 名稱）
- [ ] Require conversation resolution
- [ ] Restrict who can push：只選信任團隊
- [ ] Do not allow force pushes／deletions

其他：

- [ ] Settings → Pages：Source = GitHub Actions（`pages.yml`）
- [ ] Settings → Actions → General → Workflow permissions：Read repository contents
- [ ] Settings → Actions → General → Fork pull request workflows：Require approval for first-time contributors
- [ ] Settings → Code security：啟用 Dependabot alerts／security updates
- [ ] Settings → Code security：啟用 Secret scanning 與 Push protection
- [ ] Settings → Code security：啟用 Private vulnerability reporting
- [ ] Settings → Tags／Rulesets：保護 `v*`
- [ ] 外部 PR 只能新增或變更 `status=experimental` 的模組；既有 `official`／`reviewed` 不可由 fork PR 修改（CI 會擋）

## 三之一、H `campus-toolkit-module-template`

Settings → Branches → `main`：

- [ ] Require a pull request before merging（approvals 可設 0）
- [ ] Require status checks：`module-check`（workflow `CI` 的 job 名稱）；分支須跟上最新
- [ ] Do not allow force pushes／deletions
- [ ] Settings → Code security：啟用 Dependabot alerts／security updates、Private vulnerability reporting
- [ ] 維持 Template repository 設定與 GitHub Actions CI

## 四、標籤與版本

- [ ] A：`v0.xxx` 標籤由維護者在 release commit 建立
- [ ] B：`v1.x` 標籤供市集以 `github:takan003/module-sdk#v1.x` 釘版
- [ ] C：`v1.x` 標籤標記市集治理版本
- [ ] （選用）Settings → Tags → 保護 `v*`，禁止刪除與強制移動

## 五、外部 PR 的處理方式

### A／B

1. 直接關閉 PR。
2. 回覆：

   > 本專案由信任團隊維護，不接受外部 PR。  
   > 請 fork 本 repo 自行維護。模組市集採公開招募＋邀請審核，若要投稿請先開 issue 申請邀請。

### C

1. 先確認作者已開 issue 申請並取得維護者邀請；未取得邀請的 PR 直接關閉。
2. 確認投稿 PR 的 `status` 是 `experimental`、作者簽章有效、CI 通過。
3. 依 `docs/投稿與審核流程.md` 人審。
4. 通過才由維護者改成 `reviewed`（保留作者簽章）／`official` 並 merge。
5. 不通過就維持 `experimental` 或關閉 PR，並留下原因。

## 六、已加入 repo 的項目

- [x] `.github/CODEOWNERS`（自動指定 `@takan003` 審核）
- [x] `.github/ISSUE_TEMPLATE/`（bug／feature／contact links）
- [x] GitHub Actions 已 pin 到 commit SHA（checkout／setup-node／pages 系列）

## 七、可選

- [ ] 開啟 Discussions（若要讓使用者社群討論）
- [ ] 設定 Dependabot 自動更新 GitHub Actions（更新後仍會是 SHA pin）

