# unified-portal 产品边界定义

> 日期：2026-06-07 | 状态：生效中

## 定位
统一登录门户。SSO 入口平台。

## 做什么
- 统一登录入口（所有平台的 SSO 登录页面）
- 登录后的导航页（跳转到各业务平台）

## 不做什么
- ❌ 用户管理（→ auth-service）
- ❌ 运营数据（→ account-dashboard）

## 与其他平台的边界
| 平台 | 关系 |
|------|------|
| auth-service | unified-portal 是前端入口，auth-service 是后端认证 |
| account-dashboard | unified-portal 管登录，account-dashboard 管外部账号 |

## 需求归属关键词
门户、登录入口、SSO 入口
