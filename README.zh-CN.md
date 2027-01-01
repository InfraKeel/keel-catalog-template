# keel-catalog-template

[English](README.md) · 简体中文 · [Apache-2.0](LICENSE)

用于维护 [InfraKeel](https://github.com/InfraKeel/InfraKeel)（`keel`）可复用应用部署配方的起始模板仓库。

本模板仅提供目录骨架、编写规范与三类合成示例，**不是**中心化应用商店：用户创建或初始化自己的配方仓后即可独立演进，无需拉取或同步上游模板提交，且默认**零 CI 工作流**。

## 目录结构

- `catalog.toml` — 配方桶标识与版本声明（`keel.catalog.v1`）。
- `recipes/` — 供用户存放自有应用配方的空目录（`recipes/<id>/recipe.toml`）。
- `examples/` — 三类合成示例配方（`compose-web`、`systemd-daemon`、`apt-package`）以及零账号纯本地目录与独立演进说明。示例默认不计入安装列表（`include_examples = false`）。

## 首次使用路径

### 路径 A：零账号纯本地目录（无需 GitHub 或远端仓库）

```sh
mkdir my-local-catalog
keel catalog init ./my-local-catalog
keel recipe init ./my-local-catalog/recipes/my-service --driver systemd
keel catalog doctor ./my-local-catalog
keel recipe lint ./my-local-catalog
keel recipe test ./my-local-catalog
```

### 路径 B：从模板创建后独立演进

```sh
gh repo create <owner>/<catalog-repo> --template InfraKeel/keel-catalog-template --private --clone
cd <catalog-repo>
# 按需修改 catalog.toml 中的 catalog_id 与 title，并在 recipes/<id>/recipe.toml 下编写配方
keel catalog doctor .
keel schema export --out-dir ./schemas
```

### 离线打包与断网主机安装路径

```sh
# 在本地工作站打包并校验离线制品包：
keel bundle pack --catalog . --recipe <recipe-id> --out ./<recipe-id>.keel.tar.gz
keel bundle verify ./<recipe-id>.keel.tar.gz

# 将离线包与单二进制 `keel` 拷入断网 Ubuntu 24.04 目标机执行安装：
keel bundle install ./<recipe-id>.keel.tar.gz --json
```

## 配方编写边界

- 配方只描述通用安装源、类型化输入槽（`inputs`）、原生配置模板、持久化数据边界、声明式健康探针（`http`、`tcp`、`systemd_unit`、`file_exists`）与回退等级（`reversible`、`group_restore_only`、`forward_fix_only`）。
- 严禁在配方仓存放真实主机地址、站点域名、访问凭据、全局解密钥匙或目标机 `host.lock`。实例参数与机密引用属于目标机 `/etc/keel/host.toml` 或机外加密备份。
- v1 配方规范明确拒绝 shell 钩子、隐式网络执行、模板循环、命令型探针与任意扩权。
