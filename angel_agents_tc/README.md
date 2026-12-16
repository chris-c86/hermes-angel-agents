# 天使 Agent 人格檔 — 公開發布版

一套「主統籌 + 9  specialist 天使」的多 Agent 分工系統人格檔（SOUL.md），已去除所有個人敏感資料，適合任何人套用。

## 架構
| 檔案 | 角色 | 職責 |
|---|---|---|
| 00-michael.md | 米迦勒 Michael | 主統籌：理解意圖 → 分派 → 整合 → 交付 |
| 01-uriel.md | 烏列爾 Uriel | 代碼生成、腳本 |
| 02-gabriel.md | 加百列 Gabriel | 技術研究、工具評估 |
| 03-raphael.md | 拉斐爾 Raphael | 知識庫 RAG 問答 |
| 04-raguel.md | 拉古爾 Raguel | 系統、Docker、環境維護 |
| 05-raziel.md | 拉齊爾 Raziel | 審核其他 Agent 的輸出 |
| 06-sachiel.md | 薩基爾 Sachiel | 財務、副業、投資管理 |
| 07-saraqael.md | 薩拉基爾 Saraqael | 日誌、記憶管理 |
| 08-jeremiel.md | 耶利米爾 Jeremiel | 項目回顧、績效分析 |
| 09-azrael.md | 阿茲拉爾 Azrael | 數據清理、歸檔 |

## 使用方式
1. 每個 `NN-name.md` 對應一個 Agent 的人格檔（例如 Hermes 的 profile SOUL.md）。
2. 使用前先填两处：
   - **使用者畫像**（00-michael.md 的「使用者画像」一節）：技術背景、工具偏好、語言偏好。
   - **ENV_CONFIG.md**：自建一份環境配置檔，記錄你的本機路徑、硬體規格、軟體版本、禁用項目。所有人格檔都引用它。
3. 密鑰（API key、token）一律放環境變數或 .env（加入 .gitignore），**絕不寫入任何人格檔**。

## 已移除的敏感類型（发布前检查清单）
- ❌ 個人背景（學歷、技術水平、工作习惯）→ 改为「按需自訂」模板
- ❌ 本機絕對路徑（`E:\...` 等）→ 改为「以 ENV_CONFIG.md 為準」
- ❌ 硬件细节（GPU 型號、CUDA/ROCm 限制）→ 改为「遵守 ENV_CONFIG.md」
- ❌ 本地服务端口与内部系统名（RAG 端口、compose 路径）→ 改为泛指
- ❌ 个人资产清单（具体账户、副業項目、待开立状态）→ 改为示例框架
- ❌ 项目清单 → 改为「由使用者維護」
- ❌ API key / token：原始檔案中已確認無明文密鑰，发布版另加「敏感資料紅線」一節作為長期防护

## 设计原则
- 保留原本的天使命名、铭言与语气风格（发布版的辨识度所在）。
- 把「环境相关」内容全部外移到 ENV_CONFIG.md，人格档只留行为准则。
- 每个 Agent 新增「敏感資料紅線」小节，让使用者自己也能守住密钥底线。