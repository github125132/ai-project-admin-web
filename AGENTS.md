# {{SUBREPO_ADMIN_DIR}} 管理端

基于 [yudao-ui-admin-vue3](https://gitee.com/yudaocode/yudao-ui-admin-vue3) 构建的 PC 管理后台，面向管理员和运营人员提供完整的业务管理能力。

## 技术栈

- Vue 3 + TypeScript
- Element Plus
- Vite
- UnoCSS
- Pinia
- pnpm

## 目录结构约定

```text
src/
├── api/{{ADMIN_API_ROOT}}/{resource}/   # 接口封装，每个资源一个目录
│   └── index.ts
├── views/{{ADMIN_VIEW_ROOT}}/{resource}/ # 页面，每个资源一个目录
│   ├── index.vue                        # 列表页
│   └── {Resource}Form.vue              # 表单弹窗
├── components/                           # 公共组件
├── config/                               # 配置（axios、路由等）
├── hooks/                                # 组合式函数
├── router/                               # 路由配置
├── store/                                # Pinia 状态管理
└── utils/                                # 工具函数
```

## 编码规范

### 沿用现有框架风格

- 不重建工程，不绕过现有 `@/config/axios` 请求封装，不另引入 UI 框架
- 列表页沿用 `ContentWrap`、`Pagination`、`Icon`、`dict-tag` 和 Element Plus 表格/表单组件
- 表单弹窗沿用 `Dialog`，使用 `dialogVisible`、`dialogTitle`、`formLoading`、`formType`、`formData`、`formRules`、`formRef`
- 权限按钮使用 `v-hasPermi`，权限码与后端保持一致

### 命名约定

**常用变量**：`loading`、`total`、`list`、`queryParams`、`queryFormRef`、`formRef`

**页面方法**：`getList`、`handleQuery`、`resetQuery`、`openForm`、`handleDelete`、`handleExport`、`submitForm`、`resetForm`

**API 方法**：`getXxxPage`、`getXxx`、`createXxx`、`updateXxx`、`deleteXxx`、`exportXxx`

### 代码格式

- 2 空格缩进
- 单引号
- 不使用分号
- `printWidth` 100
- 遵循 `.editorconfig` 和 `prettier.config.js`

## 展示文案与状态规范

- 页面标题、菜单、按钮、表单标签、表格列名、提示信息等用户可见内容**必须使用中文**
- 代码中的变量名、方法名、接口字段使用英文
- **禁止**将后端状态码、枚举名、英文编码直接展示给用户（如 `DRAFT`、`APPROVED`、`status=1`、`true/false`）
- 状态展示遵循根仓"状态字段双轨规则"：
  - 有系统字典 → 使用 `<dict-tag :type="..." :value="status" />`
  - 无字典（枚举/计算）→ 直接渲染后端返回的 `statusName`
- 前端本地选项映射只能用于展示辅助，不能作为核心业务判断唯一依据

### 状态选项示例

```ts
const statusOptions = [
  { label: '草稿', value: 1 },
  { label: '待审核', value: 2 },
  { label: '已审核', value: 3 },
  { label: '已归档', value: 4 }
]
```

提交接口时使用 `value`，展示时使用 `label`。

## 接口约定

- 管理端接口对接后端 `{{API_PREFIX_ADMIN}}/{功能}` 路径
- 涉及状态字段时，优先使用后端返回的 `status` + `statusName`
- 空状态、错误提示、确认弹窗、操作反馈必须使用中文

## Git 远端管理

本子仓采用双远端策略：

- `upstream`：保留框架上游仓库，用于同步框架更新
- `origin`：指向内网业务仓库，用于日常开发提交

初始化命令模板：

```bash
git remote rename origin upstream
git remote add origin "http://${GIT_INTERNAL_USER}@${GIT_INTERNAL_HOST}/{{GIT_INTERNAL_GROUP}}/{{SUBREPO_ADMIN_DIR}}.git"
git config user.name  "$GIT_USER_NAME"
git config user.email "$GIT_USER_EMAIL"
```

同步上游框架更新：

```bash
git fetch upstream
git merge upstream/master
```

当前默认分支：`master`

## 提交规范

与根仓一致：`{类型}: {模块}: {简述}`。类型见根仓 `docs/02-Git仓库初始化引导.md` 第 8 节。

## 禁止事项

- 不得重建管理端工程
- 不得绕过现有请求封装和 UI 组件体系
- 不得在页面上出现用户不可理解的状态码或英文编码
- 不得把业务状态中文映射散落在多个页面中（优先抽取为统一选项或字典）
- 涉及审核、归档等流程时，状态流转规则以后端为准
- 不得提交 `node_modules`、`dist`、日志文件
