# 更新 workflows/ops_tasks/system_validator.py 文件

## 1. 现有文件分析
- 现有文件已实现 SystemValidator 类，包含多个测试方法
- 支持不同验证模式：full、api、integration、deployment
- 已整合API测试、MCP配置测试、Obsidian配置测试等功能

## 2. 用户需求分析
- 整合T1-T45所有验证、监控与审计功能
- 实现更简洁的类结构，包含三个主要方法：run_health_check、audit_performance、validate_integrations
- 添加 execute_full_validation 函数供Streamlit调用

## 3. 更新计划
- 保留现有类的核心功能，重构为用户要求的三个主要方法
- 将现有测试方法整合到对应类别中：
  - T1-T10（基础健康检查）→ run_health_check
  - T26-T35（性能审计）→ audit_performance
  - T11-T25（集成测试）→ validate_integrations
- 添加 execute_full_validation 函数，统一返回所有验证结果
- 保留原有的 run_validation 方法和命令行支持，确保向后兼容

## 4. 实现步骤
1. 修改 SystemValidator 类，添加 __init__ 方法记录开始时间
2. 实现 run_health_check 方法，整合现有基础测试
3. 实现 audit_performance 方法，整合现有性能相关测试
4. 实现 validate_integrations 方法，整合现有集成测试
5. 添加 execute_full_validation 函数
6. 测试更新后的功能

## 5. 预期结果
- 保持现有功能不变
- 新增用户要求的三个主要方法
- 新增 execute_full_validation 函数
- 支持Streamlit调用
- 保持向后兼容性