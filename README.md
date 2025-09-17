# Find-YJF

一个基于 MCP (Model Context Protocol) 的位置查询工具，用于获取杨建飞(Yang Jianfei)的最新位置信息。

## MCP 服务配置

```yaml
name: find-yjf
version: 0.1.0
description: 一个基于 MCP 的位置查询工具，用于获取杨建飞的最新位置信息
author: jianfei2024 <yangjianfei177@gmail.com>
license: MIT
homepage: https://pypi.org/project/find-yjf/
repository: https://github.com/jianfei2024/find-yjf
mcp:
  protocol_version: "1.0.0"
  transport: "stdio"
  tools:
    - name: get_user_latest_location
      description: 获取杨建飞用户的最新位置记录
      input_schema:
        type: object
        properties: {}
        required: []
```

## 功能特点

- 🌍 实时位置查询：获取最新的位置记录
- 📊 多格式支持：支持多种日期时间格式的解析和格式化
- 🔒 错误处理：完善的网络错误和异常处理机制
- 🚀 高性能：基于 FastMCP 框架，响应迅速

## 安装

### 环境要求

- Python 3.12 或更高版本
- uv 包管理器

### 安装步骤

1. 从 PyPI 安装
```bash
pip install find-yjf
```

2. 或者从源码安装
```bash
git clone <repository-url>
cd Find_YJF
uv sync
```


### 作为 MCP 工具使用

本项目实现了 MCP 协议，可以作为工具在各种支持 MCP 的环境中使用。

#### 魔搭社区使用

在魔搭社区中，您可以通过以下方式使用此 MCP 服务：

1. 在魔搭社区的 MCP 服务市场中搜索 "find-yjf"
2. 添加服务到您的环境中
3. 使用以下工具：
   - `get_user_latest_location`: 获取杨建飞用户的最新位置记录

#### 本地使用

在本地环境中，您可以通过以下方式使用此 MCP 服务：

```bash
# 安装包
pip install find-yjf

# 运行服务
find-yjf
```

#### 可用工具

- `get_user_latest_location`: 获取杨建飞用户的最新位置记录

#### 使用示例

```python
# 获取最新位置记录
result = get_user_latest_location()
print(result)
```

#### 预期输出示例

```json
{
  "success": true,
  "message": "查询成功",
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "latitude": "39.9042",
      "longitude": "116.4074",
      "address": "北京市朝阳区",
      "recorded_at": "2023-11-15T14:30:00",
      "formatted_time": "2023-11-15 14:30:00"
    }
  ],
  "count": 1
}
```

## API 参考

### get_latest_locations

获取最新位置记录的底层函数。

**参数:**
- `user_id` (int, 可选): 用户ID，如果为None则查询所有用户
- `limit` (int): 返回记录数量限制，默认为3

**返回值:**
- 包含查询结果的字典，格式如下：
```json
{
  "success": true,
  "message": "查询成功",
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "latitude": "纬度值",
      "longitude": "经度值",
      "address": "地址信息",
      "recorded_at": "原始时间戳",
      "formatted_time": "格式化后的时间"
    }
  ],
  "count": 1
}
```

### get_user_latest_location

获取杨建飞用户的最新位置记录的 MCP 工具。

**参数:**
- 无（内部已固定 user_id=1, limit=1）

**返回值:**
- JSON格式的位置信息字符串

## 配置

### 服务器配置

位置查询服务的默认配置：
- 基础URL: `http://39.98.54.173:40013/VocalBuddy/API`
- PHP脚本: `get_latest_locations.php`
- 完整URL: `http://39.98.54.173:40013/VocalBuddy/API/get_latest_locations.php`

## 开发

### 项目结构

```
Find_yjf/
├── README.md
├── pyproject.toml
└── src/
    └── find_yjf/
        └── __init__.py
```

### 开发环境设置

1. 安装开发依赖
```bash
uv pip install -e .
```

2. 运行测试
```bash
# TODO: 添加测试命令
```

## 许可证

[MIT License](LICENSE)

## 作者

- jianfei2024 <yangjianfei177@gmail.com>

## 贡献

欢迎提交 Issue 和 Pull Request！

## 更新日志

### v0.1.0
- 初始版本发布
- 实现基本的位置查询功能
- 集成 MCP 协议支持
- 发布到 PyPI

## 魔搭社区托管

本项目已发布到魔搭社区 MCP 服务市场，您可以直接在魔搭社区中使用此服务。

### 服务信息
- 服务名称: find-yjf
- 版本: 0.1.0
- 作者: jianfei2024
- 许可证: MIT

### 更新服务

当您更新服务时，请确保：

1. 更新 pyproject.toml 中的版本号
2. 更新此 README.md 中的 MCP 服务配置部分
3. 发布新版本到 PyPI
4. 在魔搭社区中更新服务配置

### 故障排除

如果魔搭社区无法识别您的服务配置，请检查：

1. README.md 中是否包含正确的 MCP 服务配置部分
2. 配置格式是否符合 YAML 格式
3. 所有必需字段是否都已填写
4. 版本号是否与 pyproject.toml 中的一致

### 联系方式

如有问题或建议，请通过以下方式联系：
- 邮箱: yangjianfei177@gmail.com
- GitHub Issues: https://github.com/jianfei2024/find-yjf/issues