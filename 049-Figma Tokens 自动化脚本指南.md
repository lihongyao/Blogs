# 概述

参考指南

- [Syncing design systems with Variables REST API  ↪](http://figma.com/community/file/1270821372236564565)
- [Figma REST API - Variables ↪](https://developers.figma.com/docs/rest-api/variables/)

## 背景

在日常开发中，尤其是多主题、多皮肤的项目里：

- 美术在 Figma 中更新变量（基础 Tokens / 语义化 Tokens）与前端实现常常存在时间差。
- 手动同步 Tokens（复制、粘贴、整理）既低效，又容易出错。
- 前端难以确保当前代码中的变量始终与最新设计稿一致。

为了解决这些问题，本文介绍一种基于 **Figma Variables REST API 的自动化拉取脚本**，帮助项目快速同步设计 Tokens，减少重复劳动，提高一致性。

> 温馨提示：**Figma 变量 REST API 仅对企业版开放**。
>
> 本文示例仅实现脚本级自动化同步，不包含完整的 CI/CD 集成交付。

## 目标

本脚本的目标并不是构建复杂的 CI/CD，而是：

1. 自动拉取最新 Figma 设计变量
   - 手动执行脚本即可获取最新变量数据
   - 支持基础 Tokens / 语义化 Tokens / Text Style
2. 将 Tokens 转换为可用的前端格式
   - 自动生成 CSS Variables
   - 自动生成多主题、多皮肤的变量文件
3. 降低错误与沟通成本
   - 开发不再需要手动从 Figma 中找颜色值
   - 美术更新后，开发通过脚本一键同步

> 提示：脚本本身可进一步扩展为 CI/CD 自动化，参考 Figma 官方指南 [Figma REST API - Variables ↪](https://developers.figma.com/docs/rest-api/variables/)，但当前实现聚焦在“本地自动同步”。

### 流程概述

```
Figma 设计变量
        ↓（脚本执行：REST API 拉取）
拉取 /local（取值）+ /published（定清单、updatedAt）
        ↓（脚本解析 + 未发布改动检查）
转换为前端可用格式
  ├── figma-variables.baseline.json  # 基线：已发布变量的 updatedAt 与产出值，用于未发布改动检查，也便于排查
  ├── primitives/index.css   # 基础 Tokens
  ├── fonts/index.css        # 字体相关处理，解决响应式断点字体导致 className 冗长问题
  ├── skins/*.css            # 皮肤语义 Tokens
  └── themes/*.css           # 主题语义 Tokens
```

整个流程通过一个脚本完成，无需借助外部构建工具（Style Dictionary 等），当然你也可以后续扩展。

# 特性

- 自动化同步：执行脚本即可更新所有 Tokens
- 语义化支持：基础 Tokens → 皮肤 Tokens → 多主题 Tokens
- 前端友好：输出结构化 CSS 变量
- 可扩展性高：可继续生成 TS、Tailwind 配置等
- 降低沟通成本：始终让代码与设计稿保持一致
- 以已发布为准：美术本地还没发布的改值、删除不会混进产物（见下文「以已发布为准」）

# 以已发布为准

## 为什么要同时请求 `/local` 与 `/published`

Figma Variables REST API 有两个读取接口，但**没有任何接口能直接拿到「已发布的变量值」**：

| 接口 | 返回内容 | 问题 |
| --- | --- | --- |
| `GET /v1/files/:file_key/variables/local` | 文件里所有变量的**当前值**（`valuesByMode`） | 是设计稿工作区，包含美术还没发布的改动 |
| `GET /v1/files/:file_key/variables/published` | 已发布变量的 id、名字、所属集合、`updatedAt` | **不含值** |

所以脚本的做法是：用 `/published` 决定产出哪些变量，值从 `/local` 取。

## 坑：本地未发布的改动会混进产物

美术通常在同一个文件里持续迭代。比如 v1 已发布，美术正在为 v2 修改变量，但还没发布；此时开发为 v1 重新拉取变量，`/local` 返回的就是 v2 的草稿值，产物被意外改掉。删除同理：美术本地删了变量但没发布删除，`/published` 里还有、`/local` 里已经没有，拿不到值。

## 解法：基线 + `updatedAt`

每次拉取后，脚本把每个已发布变量的 `updatedAt`（来自 `/published`）和各 mode 的产出值写入基线 `src/assets/styles/figma-variables.baseline.json`。下次拉取时逐个比对：

| 情况 | 判定 | 结果 |
| --- | --- | --- |
| 值变了，`updatedAt` 没变 | 本地改值未发布 | 沿用基线旧值，并警告 |
| 值变了，`updatedAt` 也变了 | 重新发布过 | 采用新值，更新基线 |
| 别名只是目标改名（`var(--xx)` 文本变了，指向的变量 id 没变） | 不算改值 | 采用新值 |
| 本地删了，`/published` 里还有，基线里有旧值 | 本地删除未发布 | 沿用基线旧值，并警告；引用它的别名按已发布名解析 |
| 本地删了，基线里也没有 | 拿不到值 | 警告并跳过 |
| 新变量、新 mode、没有基线（首次拉取） | — | 采用新值，写入基线 |

另外，`/published` 一个变量都没有时直接报错退出，避免产出空 CSS、清空基线。

两个命令行参数：

- `--strict`：发现未发布改动（改值或删除）就报错退出，不写任何文件，适合在提交前或 CI 中使用
- `--accept-local`：不做检查，直接采用本地值并重建基线，用于美术确认要用本地值、或基线需要重建时

## 局限：基线不是「已发布的值」

基线记录的是**上一次拉取时的产出值**，只有在「每次发布后都拉一次」的前提下，它才约等于已发布的值。检查只能保护「从上次拉取到现在，中间没有新的发布」这一种情况。

例如：

| 时间点 | 基线 | `/published` 的 `updatedAt` | `/local` 的值 |
| --- | --- | --- | --- |
| v1 发布后拉取 | 蓝，T1 | T1 | 蓝 |
| v2 发布（开发没拉取） | 蓝，T1 | **T2** | 红 |
| 美术本地改成黑（没发布） | 蓝，T1 | T2 | **黑** |
| 此时拉取 | — | T2 | 黑 |

拉取时 `updatedAt` 从 T1 变成了 T2，脚本判定为「重新发布过」并采用本地值，最终产物是**黑色，且没有警告**：发布出去的红色从未被拉取过，API 也拿不到。

规避方式：

1. **每次发布后及时拉取一次**并提交基线，哪怕当前不开发该版本（成本最低）
2. **订阅 Figma Webhook 的 `LIBRARY_PUBLISH` 事件**，在发布时自动拉取并保存基线（需要一个接收 webhook 的服务）
3. **设计侧使用 Figma Branch**，下一版本的改动在分支里进行，主文件只在合并发布时变化

> 注意：该判定依赖「美术重新发布后，`/published` 中对应变量的 `updatedAt` 会更新」，接入前建议先实测一次。

# 实现

## 1️⃣ 前置准备

1. Figma 文件

   - 确保你的设计变量（Tokens）已经在 Figma 中按约定定义好，并发布为全局变量
   - 分层管理：基础 tokens（颜色、圆角、字体等）、语义化 tokens（主题/皮肤变量）

2. Figma Personal Access Token

   - 登录 [Figma Developer ↪](https://developers.figma.com/)
   - 点击头像，选择 **Settings**，然后在弹出的面板中切换到 **Security** 选项
   - 找到 **Personal Access Tokens（个人访问令牌）** 部分（可能需要向下滚动）
   - 点击 **Create new token（创建新令牌）**
   - 填写
     - Token name：名称，随便填写，主要用于标识
     - Expiration：过期时间（根据需要）
     - Scopes：权限
       - ☑️ file_variables:red（Read variables in accessible files）

   - 保存 Tokens（重要！如果丢失，只能重新生成新密钥）

3. Figma File Key

   File Key 是 Figma 文件 URL 中的一段固定字符串，格式为：

   ```
   https://www.figma.com/file/<FILE_KEY>/<文件名>?node-id=...
   ```

   在浏览器中打开你要同步的 Figma 文件，例如：

   ```
   https://www.figma.com/file/AbCdEfGh1234567890/My-Design-File?node-id=0%3A1
   ```

   其中，`AbCdEfGh1234567890` 就是 FILE_KEY。

## 2️⃣ 编码实现

目录结构如下：

   ```shell
   $ tree scripts/gen-figma-variables 
   scripts/gen-figma-variables
   ├── index.ts
   ├── published-guard.ts
   └── type.d.ts
   ```

- `type.d.ts`：Figma 接口与 Tokens 的类型定义
- `index.ts`：拉取、解析、生成 CSS 的主流程
- `published-guard.ts`：未发布改动检查与基线读写

### `type.d.ts`

   ```ts
   // 公共类型
   export type VariableResolvedType = "BOOLEAN" | "FLOAT" | "STRING" | "COLOR";
   
   // 颜色类型示例，如果需要可扩展
   export interface Color {
     r: number;
     g: number;
     b: number;
     a: number;
   }
   
   export interface VariableAlias {
     id: string;
     type: "VARIABLE_ALIAS";
   }
   
   export type VariableScope = string[];
   export type VariableCodeSyntax = Record<string, string>;
   
   // ------------------- Local 接口 -------------------
   export interface FigmaLocalVariable {
     id: string;
     name: string;
     key: string;
     variableCollectionId: string;
     resolvedType: VariableResolvedType;
     valuesByMode: Record<string, boolean | number | string | Color | VariableAlias>;
     remote: boolean;
     description: string;
     hiddenFromPublishing: boolean;
     scopes: VariableScope[];
     codeSyntax: VariableCodeSyntax;
   }
   
   export interface FigmaLocalVariableCollection {
     id: string;
     name: string;
     key: string;
     modes: Array<{ modeId: string; name: string; parentModeId: string }>;
     defaultModeId: string;
     remote: boolean;
     hiddenFromPublishing: boolean;
     variableIds: string[];
     isExtension: boolean;
     parentVariableCollectionId: string;
     inheritedVariableIds: string[];
     localVariableIds: string[];
     variableOverrides: Record<
       string,
       Record<string, boolean | number | string | Color | VariableAlias>
     >;
     deletedButReferenced: boolean;
   }
   
   export interface FigmaLocalResponse {
     status: number;
     error: boolean;
     meta: {
       variables: Record<string, FigmaLocalVariable>;
       variableCollections: Record<string, FigmaLocalVariableCollection>;
     };
   }
   
   // ------------------- Published 接口 -------------------
   export interface FigmaPublishedVariable {
     id: string;
     subscribed_id: string;
     name: string;
     key: string;
     variableCollectionId: string;
     resolvedType: VariableResolvedType;
     updatedAt: string;
   }
   
   export interface FigmaPublishedVariableCollection {
     id: string;
     subscribed_id: string;
     name: string;
     key: string;
     updatedAt: string;
   }
   
   export interface FigmaPublishedResponse {
     status: number;
     error: boolean;
     meta: {
       variables: Record<string, FigmaPublishedVariable>;
       variableCollections: Record<string, FigmaPublishedVariableCollection>;
     };
   }
   
   // ------------------- Tokens 接口 -------------------
   export interface TokenMode {
     name: string;
     values: TokenModeValue[];
   }
   
   export interface TokenModeValue {
     key: string;
     value: string;
   }
   
   export interface Tokens {
     [key: string]: {
       modes: TokenMode[];
     };
   }
   
   export type Nested<T> = {
     [key: string]: Nested<T> | T;
   };
   
   ```

### `index.ts`

   ```ts
   import fs from "node:fs";
   import path from "node:path";
   import { fileURLToPath } from "node:url";
   
   import {
     createPublishedGuard,
     formatGuardReport,
     readBaseline,
     readGuardOptions,
     serializeBaseline,
   } from "./published-guard";
   import type { Color, FigmaLocalResponse, FigmaPublishedResponse, TokenMode, Tokens, VariableAlias } from "./type";
   
   /**
    * 美术/研发 Collection Name 约定
    * 1. 基础 tokens："primitives-color", "primitives-radius", "primitives-space"
    * 2. 皮肤 tokens: "semantic-color"
    * 3. 主题 tokens: "semantic-radius", "semantic-space"
    * 4. 字体 tokens: "text-style"
    *
    * 值取自 /local（设计稿工作区）。已发布变量在本地改了值、或删了但没重新发布时，靠 published-guard 比对
    * /published 的 updatedAt 拦下，沿用 figma-variables.baseline.json 里的旧值（本地删了、基线里也没有的只警告、不产出）：
    *   pnpm gen-figma-variables                 # 有未发布改值：沿用旧值并警告
    *   pnpm gen-figma-variables --strict        # 有未发布改值：报错退出，不写文件
    *   pnpm gen-figma-variables --accept-local  # 不检查，直接采用本地值并刷新基线
    */
   
   // Figma API 访问令牌和文件Key
   // 注意：最长有效期为90天，到期后需要重新获取
   const figmaToken = "Your_FigmaToken";
   const figmaFileKey = "Your_FigmaFileKey";
   
   // 定义输出路径
   const __filename = fileURLToPath(import.meta.url);
   const __dirname = path.dirname(__filename);
   const __root = path.resolve(__dirname, "../../");
   const styleRoot = path.resolve(__root, "src/assets/styles");
   const styleDirs = {
     core: path.resolve(styleRoot, "core"),
     tokens: path.resolve(styleRoot, "tokens"),
     skins: path.resolve(styleRoot, "skins"),
     themes: path.resolve(styleRoot, "themes"),
     fonts: path.resolve(styleRoot, "fonts"),
   } as const;
   const baselineFile = path.resolve(styleRoot, "figma-variables.baseline.json");
   
   // 接口地址
   const host = `https://api.figma.com/v1/files/${figmaFileKey}/variables`;
   
   // 主函数
   (async function main() {
     // 1. 获取 Figma 变量数据
     console.log("Fetching Figma local variables...");
     const localSource = (await fetchFigmaVariables("/local")) as FigmaLocalResponse;
   
     console.log("Fetching Figma published variables...");
     const publishedSource = (await fetchFigmaVariables("/published")) as FigmaPublishedResponse;
   
     // 变量以已发布为准：一个已发布变量都没有时中止，避免产出空 CSS、清空基线
     if (Object.keys(publishedSource.meta.variables).length === 0) {
       console.error("✗ 没有已发布的变量，请设计师先发布库再拉，本次未写任何文件");
       process.exit(1);
     }
   
     // 2. 解析变量数据（带未发布改值检查）
     console.log("Parsing variables...");
     const options = readGuardOptions();
     const previous = options.acceptLocal ? undefined : readBaseline(baselineFile, figmaFileKey);
     const guard = createPublishedGuard(publishedSource, previous);
     const { tokens: parsedVariables, missing } = parseVariables(localSource, publishedSource, guard);
   
     const driftLines = formatGuardReport(guard, options.strict);
     if (driftLines.length > 0 && options.strict) {
       console.error(driftLines.join("\n"));
       process.exit(1);
     }
     if (driftLines.length > 0) console.warn(driftLines.join("\n"));
     if (missing.length > 0) {
       console.warn(
         [
           `⚠️ ${missing.length} 个已发布变量在 Figma 本地被删了、基线里也没有旧值，本次不产出：`,
           ...missing.map((name) => `  ${name}`),
         ].join("\n"),
       );
     }
     if (options.acceptLocal) {
       console.log("ℹ️ --accept-local：不做未发布改值检查，直接采用本地值并刷新基线");
     } else if (!previous) {
       console.log("ℹ️ 本次无基线，不做未发布改值检查，只写入基线");
     }
   
     // 3. 生成 CSS 变量文件
     console.log("Generating CSS variables...");
     generateCSS(parsedVariables, { mode: "layered" });
   
     // 4. 输出基线 json（未发布改值检查用，也供排查问题使用）
     ensureDir(styleRoot);
     fs.writeFileSync(baselineFile, serializeBaseline(figmaFileKey, guard.baseline), "utf-8");
     console.log(`✅ 基线已生成: ${baselineFile}`);
   })();
   
   // ================== 工具函数 ==================
   /**
    * 确保目录存在
    * @param dir 目录路径
    */
   function ensureDir(dir: string) {
     if (!fs.existsSync(dir)) fs.mkdirSync(dir, { recursive: true });
   }
   
   /**
    * 格式化变量名为 CSS 变量，如 neutral/s01/950 转换为 --neutral-s01-950
    * @param name 变量名
    */
   function formatVariableName(name: string) {
     return `--${name
       .split("/")
       .map((s) => s.replace(/\s+/g, ""))
       .join("-")}`;
   }
   
   /**
    * 请求 Figma 变量数据
    * @param path
    */
   async function fetchFigmaVariables(path: string) {
     const res = await fetch(`${host}${path}`, {
       headers: { "X-Figma-Token": figmaToken },
     });
     if (!res.ok) throw new Error(`Failed to fetch Figma variables: ${res.statusText}`);
     return res.json();
   }
   
   /**
    * 解析 Figma 变量数据
    * 由于本地变量数据可能包含未发布的变量，需结合已发布数据进行过滤
    * 注意点：
    * 1. 变量值可能是别名（VARIABLE_ALIAS），需进一步解析
    * 2. 颜色值需转换为十六进制字符串
    * 3. 浮点数值需添加单位（如 px）—— 根据实际情况处理
    * 4. text-style 集合的变量命名需包含模式名称前缀
    * 5. 只处理需要的变量集合
    * 6. 变量命名需格式化为 CSS 变量形式
    * 7. 生成的变量按集合和模式分类存储
    * 8. 已发布数据里面不会有真正的数据，只有 id 和 key，用于过滤本地数据（这是一个坑点 😮‍💨）
    * 9. ...
    * @param localSource 本地变量数据
    * @param publishedSource 已发布变量数据
    * @param guard 未发布改值检查，见 published-guard.ts
    * @returns
    */
   function parseVariables(
     localSource: FigmaLocalResponse,
     publishedSource: FigmaPublishedResponse,
     guard: ReturnType<typeof createPublishedGuard>,
   ) {
     /**
      * 1. 获取已发布的集合和变量Keys
      */
     const publishedCollectionKeys = new Set(Object.keys(publishedSource.meta.variableCollections));
     const publishedVariableKeys = new Set(Object.keys(publishedSource.meta.variables));
   
     /**
      * 2. 在本地数据中过滤出已发布的集合和变量对应的数据体
      */
     const variableCollections = Object.fromEntries(
       Object.entries(localSource.meta.variableCollections).filter(([key]) => publishedCollectionKeys.has(key)),
     );
     const variables = Object.fromEntries(
       Object.entries(localSource.meta.variables).filter(([key]) => publishedVariableKeys.has(key)),
     );
   
     /**
      * 3. 定义变量，存储解析结果（json）
      */
     const parsedVariables: Tokens = {};
     /** 本地已删、基线里也没有旧值的已发布变量 */
     const missing = new Set<string>();
     const publishedVariables = publishedSource.meta.variables;
   
     /**
      * 4. 遍历集合，解析变量
      */
   
     for (const collection of Object.values(variableCollections)) {
       const { modes, name: collectionName } = collection;
       // 本地删了没发布的变量已不在 variableIds 里，按已发布清单补在后面
       const variableIds = [
         ...collection.variableIds,
         ...Object.values(publishedVariables)
           .filter(
             ({ id, variableCollectionId }) =>
               variableCollectionId === collection.id && !collection.variableIds.includes(id),
           )
           .map(({ id }) => id),
       ];
   
       const modesData: TokenMode[] = [];
   
       for (const mode of modes) {
         const modeData: TokenMode = { name: mode.name, values: [] };
   
         for (const varId of variableIds) {
           const variable = variables[varId];
           /**
            * 本地已删（仍已发布）：沿用基线旧值，基线里没有就跳过并记下
            */
           if (!variable) {
             const variableName = publishedVariables[varId]?.name;
             if (!variableName) continue;
             const restored = guard.restore({
               variableId: varId,
               name: `${collectionName} / ${variableName}`,
               mode: mode.name,
             });
             if (restored === undefined) {
               missing.add(`${collectionName} / ${variableName}`);
               continue;
             }
             modeData.values.push({
               key: formatVariableName(collectionName === "text-style" ? `${mode.name}-${variableName}` : variableName),
               value: restored,
             });
             continue;
           }
   
           /**
            * 获取当前 mode 下的变量值（初始值）
            */
           let value = variable.valuesByMode[mode.modeId];
           let aliasOf: string | undefined;
   
           /**
            * 处理引用变量 (VARIABLE_ALIAS)
            * 判断 value 是否是别名，即语义化变量，引用了另一个变量
            */
           if (value && typeof value === "object" && (value as VariableAlias).type === "VARIABLE_ALIAS") {
             const aliasId = (value as VariableAlias).id;
             // 目标本地已删但仍已发布、基线里有：按已发布名引用
             const aliasName =
               variables[aliasId]?.name ?? (guard.has(aliasId) ? publishedVariables[aliasId]?.name : undefined);
             if (!aliasName) continue;
             aliasOf = aliasId;
             value = `var(${formatVariableName(aliasName)})`;
           }
   
           /**
            * 处理颜色
            */
           if (variable.resolvedType === "COLOR" && typeof value === "object") {
             value = figmaColorToHex(value as Color);
           }
   
           /**
            * 处理浮点数
            */
           if (variable.resolvedType === "FLOAT" && typeof value === "number") {
             value = `${value}px`;
           }
   
           /**
            * 处理字体 Tokens key
            */
           let key = variable.name;
           if (collectionName === "text-style") {
             key = `${mode.name}-${key}`;
           }
   
           key = formatVariableName(key);
   
           /**
            * 存储
            */
           const output = guard.resolve({
             variableId: variable.id,
             name: `${collectionName} / ${variable.name}`,
             mode: mode.name,
             value: String(value),
             aliasOf,
           });
           modeData.values.push({ key, value: output });
         }
   
         modesData.push(modeData);
       }
   
       parsedVariables[collectionName] = { modes: modesData };
     }
   
     return { tokens: parsedVariables, missing: [...missing] };
   }
   
   /**
    * 将 Figma 颜色对象转换为十六进制字符串
    * @param color Figma 颜色对象
    */
   function figmaColorToHex(color: Color): string {
     const { r, g, b, a } = color;
     const toHex = (c: number) =>
       Math.round(c * 255)
         .toString(16)
         .padStart(2, "0");
     const alphaHex = a === 1 ? "" : toHex(a);
     return `#${toHex(r)}${toHex(g)}${toHex(b)}${alphaHex}`;
   }
   
   /**
    * 获取文件头
    * @returns
    */
   function getFileHeader() {
     const now = new Date().toISOString();
     return `/* 
     温馨提示：
     ⚠️ 本文件由自动化脚本 gen-figma-variables 生成，请勿手动修改
     ⏰ 生成时间：${now}
   */\n\n`;
   }
   
   /**
    * 压缩 CSS
    * @param css
    * @returns
    */
   function minifyCSS(css: string): string {
     return (
       css
         // 移除注释
         .replace(/\/\*[\s\S]*?\*\//g, "")
         // 移除换行
         .replace(/\n+/g, "")
         // 移除多余空格
         .replace(/\s{2,}/g, " ")
         // 去掉符号两侧空格
         .replace(/\s*([{}:;,])\s*/g, "$1")
         // 去掉最后一个分号前的空格
         .replace(/;}/g, "}")
         .trim()
     );
   }
   
   /**
    * 生成字体 class CSS（h5 / tablet / pc）
    */
   function generateFontClassesCSS(tokens: Tokens): string {
     const textStyleCollection = tokens["text-style"];
     if (!textStyleCollection) return "";
   
     let css = "";
   
     /* ========== h5 ========== */
     css += `/* h5 */\n`;
     textStyleCollection.modes
       .filter((mode) => mode.name === "h5")
       .forEach((mode) => {
         mode.values.forEach((v) => {
           const className = v.key.replace(/^--h5-/, "");
           css += `.${className} { font-size: var(${v.key}); }\n`;
         });
       });
   
     /* ========== tablet ========== */
     css += `\n/* tablet */\n@media (min-width: 1024px) {\n`;
     textStyleCollection.modes
       .filter((mode) => mode.name === "h5")
       .forEach((mode) => {
         mode.values.forEach((v) => {
           const className = v.key.replace(/^--h5-/, "");
           const tabletVar = v.key.replace(/^--h5-/, "--tablet-");
           css += `  .${className} { font-size: var(${tabletVar}); }\n`;
         });
       });
     css += `}\n`;
   
     /* ========== pc ========== */
     css += `\n/* pc */\n@media (min-width: 1440px) {\n`;
     textStyleCollection.modes
       .filter((mode) => mode.name === "h5")
       .forEach((mode) => {
         mode.values.forEach((v) => {
           const className = v.key.replace(/^--h5-/, "");
           const pcVar = v.key.replace(/^--h5-/, "--pc-");
           css += `  .${className} { font-size: var(${pcVar}); }\n`;
         });
       });
     css += `}\n`;
   
     return css;
   }
   
   // ================== 生成文件 ==================
   
   /**
    * 📃 生成基础的 tokens
    * @param tokens
    */
   function generatorPrimitives(tokens: Tokens) {
     const tokensOutputFile = path.join(styleDirs.tokens, "index.css");
   
     ensureDir(styleDirs.tokens);
   
     const header = getFileHeader();
   
     let cssContent = ":root {\n";
   
     // 处理 primitives 开头的 tokens
     Object.entries(tokens).forEach(([collectionName, collection]) => {
       if (!collectionName.includes("primitives")) return;
       collection.modes.forEach((mode) => {
         cssContent += `  /* ${collectionName} - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           cssContent += `  ${v.key}: ${v.value};\n`;
         });
         cssContent += "\n";
       });
     });
   
     // 处理 text-style
     if (tokens["text-style"]) {
       const textStyleCollection = tokens["text-style"];
       textStyleCollection.modes.forEach((mode) => {
         cssContent += `  /* text-style - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           cssContent += `  ${v.key}: ${v.value};\n`;
         });
         cssContent += "\n";
       });
     }
   
     cssContent += "}\n";
   
     fs.writeFileSync(tokensOutputFile, header + cssContent, "utf-8");
     console.log(`✅ Primitives tokens 已生成: ${tokensOutputFile}`);
   }
   
   /**
    * 📃 生成皮肤 Tokens
    * @param tokens
    */
   function generatorSkins(tokens: Tokens) {
     ensureDir(styleDirs.skins);
   
     const header = getFileHeader();
   
     const semanticColorCollection = tokens["semantic-color"];
     if (!semanticColorCollection) return;
   
     semanticColorCollection.modes.forEach((mode) => {
       const filePath = path.join(styleDirs.skins, `${mode.name}.css`);
   
       let cssContent = `/* semantic-color - ${mode.name} */\n`;
       cssContent += `[data-skin="${mode.name}"] {\n`;
       mode.values.forEach((v) => {
         cssContent += `  ${v.key}: ${v.value};\n`;
       });
       cssContent += "}\n";
   
       fs.writeFileSync(filePath, header + cssContent, "utf-8");
       console.log(`✅ Skin CSS 已生成: ${filePath}`);
     });
   }
   
   /**
    * 📃 生成主题 Tokens
    * @param tokens
    */
   function generatorThemes(tokens: Tokens) {
     ensureDir(styleDirs.themes);
   
     const header = getFileHeader();
   
     const themeCollections = ["semantic-radius", "semantic-space"];
     const modeNamesSet = new Set<string>();
   
     // 收集所有模式名称
     themeCollections.forEach((collectionName) => {
       const collection = tokens[collectionName];
       if (!collection) return;
       collection.modes.forEach((mode) => {
         modeNamesSet.add(mode.name);
       });
     });
   
     const modeNames = Array.from(modeNamesSet).sort();
   
     modeNames.forEach((modeName) => {
       const filePath = path.join(styleDirs.themes, `${modeName}.css`);
   
       let cssContent = `/* ${modeName} */\n`;
       cssContent += `[data-theme="${modeName}"] {\n`;
   
       themeCollections.forEach((collectionName) => {
         const collection = tokens[collectionName];
         if (!collection) return;
         const mode = collection.modes.find((m) => m.name === modeName);
         if (!mode) return;
   
         cssContent += `  /* ${collectionName} */\n`;
         mode.values.forEach((v) => {
           cssContent += `  ${v.key}: ${v.value};\n`;
         });
         cssContent += "\n";
       });
   
       cssContent += "}\n";
   
       fs.writeFileSync(filePath, header + cssContent, "utf-8");
       console.log(`✅ Theme CSS 已生成: ${filePath}`);
     });
   }
   
   /**
    * 📃 生成字体 class CSS 文件
    * @param tokens
    */
   function generatorFonts(tokens: Tokens) {
     ensureDir(styleDirs.fonts);
   
     const header = getFileHeader();
     const filePath = path.join(styleDirs.fonts, "index.css");
   
     let cssContent = header;
     cssContent += generateFontClassesCSS(tokens);
   
     fs.writeFileSync(filePath, cssContent, "utf-8");
     console.log(`✅ Fonts CSS 已生成: ${filePath}`);
   }
   
   /**
    * 📃 生成核心 CSS（基础 tokens + 字体 tokens）
    * @param tokens
    */
   export function generatorLayeredCSS(tokens: Tokens) {
     ensureDir(styleDirs.core);
   
     const coreOutputFile = path.join(styleDirs.core, "index.css");
     const header = getFileHeader();
   
     let css = "";
   
     /* ========== 1. :root tokens ========== */
     css += `/* =====================\n * Base Tokens (:root)\n * ===================== */\n`;
     css += `:root {\n`;
   
     // primitives
     Object.entries(tokens).forEach(([collectionName, collection]) => {
       if (!collectionName.includes("primitives")) return;
       collection.modes.forEach((mode) => {
         css += `  /* ${collectionName} - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           css += `  ${v.key}: ${v.value};\n`;
         });
         css += "\n";
       });
     });
   
     // text-style tokens
     if (tokens["text-style"]) {
       tokens["text-style"].modes.forEach((mode) => {
         css += `  /* text-style - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           css += `  ${v.key}: ${v.value};\n`;
         });
         css += "\n";
       });
     }
   
     css += `}\n\n`;
   
     /* ========== 2. Font Classes ========== */
     css += `/* =====================\n * Font Classes\n * ===================== */\n`;
     css += generateFontClassesCSS(tokens);
   
     fs.writeFileSync(coreOutputFile, header + css, "utf-8");
     console.log(`✅ Core CSS (tokens + fonts) 已生成: ${coreOutputFile}`);
   }
   
   /**
    * 📃 生成全集 CSS（core + skins + themes）
    */
   function generatorBundledCSS(tokens: Tokens, options?: { minify?: boolean }) {
     ensureDir(styleDirs.core);
   
     const outputFile = path.join(styleDirs.core, "index.css");
     const header = getFileHeader();
   
     let css = "";
   
     /* ========== 1. :root 基础 tokens ========== */
     css += `/* =====================\n * Base Tokens (:root)\n * ===================== */\n`;
     css += `:root {\n`;
   
     // primitives
     Object.entries(tokens).forEach(([collectionName, collection]) => {
       if (!collectionName.includes("primitives")) return;
       collection.modes.forEach((mode) => {
         css += `  /* ${collectionName} - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           css += `  ${v.key}: ${v.value};\n`;
         });
         css += "\n";
       });
     });
   
     // text-style tokens
     if (tokens["text-style"]) {
       tokens["text-style"].modes.forEach((mode) => {
         css += `  /* text-style - ${mode.name} */\n`;
         mode.values.forEach((v) => {
           css += `  ${v.key}: ${v.value};\n`;
         });
         css += "\n";
       });
     }
   
     css += `}\n\n`;
   
     /* ========== 2. Font Classes ========== */
     css += `/* =====================\n * Font Classes\n * ===================== */\n`;
     css += generateFontClassesCSS(tokens);
     css += `\n`;
   
     /* ========== 3. Skins ========== */
     const semanticColor = tokens["semantic-color"];
     if (semanticColor) {
       css += `/* =====================\n * Skins\n * ===================== */\n`;
       semanticColor.modes.forEach((mode) => {
         css += `[data-skin="${mode.name}"] {\n`;
         mode.values.forEach((v) => {
           css += `  ${v.key}: ${v.value};\n`;
         });
         css += `}\n\n`;
       });
     }
   
     /* ========== 4. Themes ========== */
     const themeCollections = ["semantic-radius", "semantic-space"];
     const modeNames = new Set<string>();
   
     themeCollections.forEach((name) => {
       tokens[name]?.modes.forEach((m) => {
         modeNames.add(m.name);
       });
     });
   
     if (modeNames.size > 0) {
       css += `/* =====================\n * Themes\n * ===================== */\n`;
   
       Array.from(modeNames)
         .sort()
         .forEach((modeName) => {
           css += `[data-theme="${modeName}"] {\n`;
   
           themeCollections.forEach((collectionName) => {
             const collection = tokens[collectionName];
             if (!collection) return;
   
             const mode = collection.modes.find((m) => m.name === modeName);
             if (!mode) return;
   
             css += `  /* ${collectionName} */\n`;
             mode.values.forEach((v) => {
               css += `  ${v.key}: ${v.value};\n`;
             });
             css += "\n";
           });
   
           css += `}\n\n`;
         });
     }
   
     const finalCSS = options?.minify ? minifyCSS(css) : header + css;
   
     fs.writeFileSync(outputFile, finalCSS, "utf-8");
     console.log(`✅ Common CSS 已生成: ${outputFile} ${options?.minify ? "(minified)" : ""}`);
   }
   // ================== 组合生成 ==================
   
   /**
    * 统一生成入口
    * 根据 mode 生成不同组织方式的 CSS 文件
    *
    * @param parsedVariables Figma 解析后的完整 tokens
    * @param options.mode 可选模式：
    * - split：全部拆开（tokens / fonts / skins / themes）
    * - core：基础 tokens + skins + themes（多文件）
    * - minified：全量合并为单文件
    */
   export function generateCSS(
     parsedVariables: Tokens,
     options: { mode: "split" | "layered" | "bundle" } = { mode: "split" },
   ) {
     switch (options.mode) {
       case "split":
         generatorPrimitives(parsedVariables);
         generatorFonts(parsedVariables);
         generatorSkins(parsedVariables);
         generatorThemes(parsedVariables);
         console.log("✅ CSS 已生成（split mode）");
         break;
   
       case "layered":
         generatorLayeredCSS(parsedVariables);
         generatorSkins(parsedVariables);
         generatorThemes(parsedVariables);
         console.log("✅ CSS 已生成（layered mode）");
         break;
   
       case "bundle":
         generatorBundledCSS(parsedVariables, { minify: false });
         console.log("✅ CSS 已生成（bundle mode）");
         break;
   
       default:
         throw new Error(`Unsupported generate mode: ${options.mode}`);
     }
   }
   
   ```

### `published-guard.ts`

   ```ts
   // 「未发布改值」检查 + 基线 json（src/assets/styles/figma-variables.baseline.json）
   //
   // 背景：Figma REST 拿不到已发布的变量值，值只能从 /local（设计稿工作区）取；
   //   设计在本地改了已发布变量的值但没重新发布（比如在做下一版），直接拉会把这些值带进 CSS。
   // 判定：/published 每个变量带 updatedAt。基线 json 记下上次产出时每个变量的 updatedAt 与各 mode 的值，
   //   重新拉取时「值变了、updatedAt 没变」就是本地未发布的改动 → 沿用基线里的旧值并列出来。
   //   updatedAt 变了（重新发布过）、新变量、新 mode、没有基线时都直接用新值。
   //   别名按指向的变量 id 比较：只是目标改名（var(--xx) 文本变了）不算改值。
   // 本地删除没发布：变量还在 /published、/local 里已经没有，基线里有就用 restore 沿用旧值（也列出来），
   //   基线里没有（首次拉取、--accept-local）才拿不到值，由脚本警告并跳过。
   // 基线 json 同时也是排查用的变量清单（替代原来的 figma-variables.json）。
   // 命令行：
   //   --strict        发现未发布改动就报错退出，不写任何文件
   //   --accept-local  不做检查，直接用本地值并刷新基线（设计确认要用本地值、或基线需要重建时）
   import fs from "node:fs";
   
   import type { FigmaPublishedResponse } from "./type";
   
   type TBaselineValue = {
     value: string;
     /** 别名指向的变量 id；别名之间只比这个，不比 var(--xx) 文本 */
     aliasOf?: string;
   };
   
   type TBaselineVariable = {
     /** 集合 / 变量名 */
     name: string;
     /** /published 里的 updatedAt */
     updatedAt: string;
     /** mode 名 → 值 */
     values: Record<string, TBaselineValue>;
   };
   
   /** variableId → 记录 */
   export type TBaselineVariables = Record<string, TBaselineVariable>;
   
   export type TBaselineFile = {
     note: string;
     fileKey: string;
     variables: TBaselineVariables;
   };
   
   export type TDrift = {
     /** 集合 / 变量名 */
     name: string;
     mode: string;
     from: string;
     to: string;
   };
   
   export type TRestored = {
     /** 集合 / 变量名 */
     name: string;
   };
   
   export type TGuardOptions = {
     strict: boolean;
     acceptLocal: boolean;
   };
   
   const BASELINE_NOTE =
     "由 gen-figma-variables 生成：已发布变量的 updatedAt 与产出值，用于「未发布改值」检查，请勿手改；需要重建时带 --accept-local 重新拉取";
   
   export const readGuardOptions = (argv = process.argv): TGuardOptions => ({
     strict: argv.includes("--strict"),
     acceptLocal: argv.includes("--accept-local"),
   });
   
   /** 读基线；文件不存在或不是这个 Figma 文件的基线时返回 undefined */
   export function readBaseline(file: string, fileKey: string): TBaselineVariables | undefined {
     if (!fs.existsSync(file)) return undefined;
   
     const baseline = JSON.parse(fs.readFileSync(file, "utf-8")) as TBaselineFile;
     return baseline.fileKey === fileKey ? baseline.variables : undefined;
   }
   
   export const serializeBaseline = (fileKey: string, variables: TBaselineVariables) =>
     `${JSON.stringify({ note: BASELINE_NOTE, fileKey, variables } satisfies TBaselineFile, null, 2)}\n`;
   
   /**
    * 建检查器：解析时每产出一个值调一次 resolve，拿回应写进产物的值。
    * previous 为空（没有基线 / --accept-local）时不做检查，只记录新基线。
    */
   export function createPublishedGuard(published: FigmaPublishedResponse, previous: TBaselineVariables | undefined) {
     const baseline: TBaselineVariables = {};
     const drifts: TDrift[] = [];
     const restored: TRestored[] = [];
   
     const resolve = ({
       variableId,
       name,
       mode,
       value,
       aliasOf,
     }: {
       variableId: string;
       /** 集合 / 变量名，用于提示 */
       name: string;
       mode: string;
       /** 已转换好的产物值（#hex / px / var(--xx)） */
       value: string;
       aliasOf?: string;
     }): string => {
       const updatedAt = published.meta.variables[variableId]?.updatedAt ?? "";
       const before = previous?.[variableId];
       const old = before?.values[mode];
       const changed = old !== undefined && (old.aliasOf || aliasOf ? old.aliasOf !== aliasOf : old.value !== value);
       const keepOld = changed && updatedAt !== "" && before?.updatedAt === updatedAt;
   
       if (keepOld) drifts.push({ name, mode, from: old.value, to: value });
   
       const next = keepOld ? old : { value, ...(aliasOf ? { aliasOf } : {}) };
       baseline[variableId] ??= { name, updatedAt, values: {} };
       baseline[variableId].values[mode] = next;
   
       return next.value;
     };
   
     /** 基线里有没有这个变量（本地删了还能不能补值） */
     const has = (variableId: string) => Boolean(previous?.[variableId]);
   
     /** 本地已删、仍已发布的变量：取基线里这个 mode 的旧值，基线没有就回 undefined */
     const restore = ({
       variableId,
       name,
       mode,
     }: {
       variableId: string;
       name: string;
       mode: string;
     }): string | undefined => {
       const before = previous?.[variableId];
       const old = before?.values[mode];
       if (!before || !old) return undefined;
   
       if (!baseline[variableId]) {
         restored.push({ name });
         baseline[variableId] = { name, updatedAt: before.updatedAt, values: {} };
       }
       baseline[variableId].values[mode] = old;
   
       return old.value;
     };
   
     return { resolve, has, restore, baseline, drifts, restored };
   }
   
   /** 报告最多列这么多条，其余只给数量 */
   const MAX_DRIFT_LINES = 50;
   
   /** 未发布改动（改值 + 本地删除）的报告；没有改动回空数组 */
   export function formatGuardReport({ drifts, restored }: { drifts: TDrift[]; restored: TRestored[] }, strict: boolean) {
     return [...formatDrifts(drifts, strict), ...formatRestored(restored, strict)];
   }
   
   function formatRestored(restored: TRestored[], strict: boolean) {
     if (restored.length === 0) return [];
   
     return [
       strict
         ? `✗ ${restored.length} 个已发布变量在 Figma 本地被删了但没发布删除（--strict），本次未写任何文件：`
         : `⚠️ ${restored.length} 个已发布变量在 Figma 本地被删了但没发布删除，已沿用上次的值：`,
       ...restored.slice(0, MAX_DRIFT_LINES).map(({ name }) => `  ${name}`),
       ...(restored.length > MAX_DRIFT_LINES ? [`  …其余 ${restored.length - MAX_DRIFT_LINES} 个省略`] : []),
       "  确认要删除：请设计发布库后再拉，产物会随已发布清单去掉",
     ];
   }
   
   function formatDrifts(drifts: TDrift[], strict: boolean) {
     if (drifts.length === 0) return [];
   
     return [
       strict
         ? `✗ ${drifts.length} 个变量值在 Figma 本地改了但没重新发布（--strict），本次未写任何文件：`
         : `⚠️ ${drifts.length} 个变量值在 Figma 本地改了但没重新发布，已沿用上次的值：`,
       ...drifts.slice(0, MAX_DRIFT_LINES).map(({ name, mode, from, to }) => `  ${name}（${mode}）：${from} → 本地 ${to}`),
       ...(drifts.length > MAX_DRIFT_LINES ? [`  …其余 ${drifts.length - MAX_DRIFT_LINES} 个省略`] : []),
       "  确认要用本地值：请设计先发布库再拉；或带 --accept-local 直接采用本地值",
     ];
   }
   ```

## 3️⃣ 快捷指令

```json
{
  "scripts": {
    "gen-figma-variables": "tsx scripts/gen-figma-variables/index.ts",
  }
}
```

```shell
# 默认：有未发布改动时沿用基线旧值并警告
$ pnpm gen-figma-variables

# 有未发布改动就报错退出，不写任何文件
$ pnpm gen-figma-variables --strict

# 不检查，直接采用本地值并重建基线
$ pnpm gen-figma-variables --accept-local
```
