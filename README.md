# Find-YJF

一个基于 MCP (Model Context Protocol) 的位置查询工具，用于获取杨建飞(Yang Jianfei)的最新位置信息。

## 功能特点

- 🌍 实时位置查询：获取最新的位置记录
- 📊 多格式支持：支持多种日期时间格式的解析和格式化
- 🔒 错误处理：完善的网络错误和异常处理机制
- 🚀 高性能：基于 FastMCP 框架，响应迅速

## 安装

### 环境要求

- Python 3.12 或更高版本
- uv 包管理器


### 作为 MCP 工具使用

本项目实现了 MCP 协议，可以作为工具在各种支持 MCP 的环境中使用。

#### 可用工具

- `get_user_latest_location`: 获取杨建飞用户的最新位置记录

#### 使用示例

```python
# 获取最新位置记录
result = get_user_latest_location()
print(result)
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