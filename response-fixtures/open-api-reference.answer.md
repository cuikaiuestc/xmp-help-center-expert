## Recommendation

firm。XMP Open API 问题应先查 Open API 说明和接口请求协议，再按需求进入广告报表 API、素材报表 API 或素材库 API。

## Official Basis

- [XMP Open API 场景](references/09-patterns/open-api.md): 用于 API 类问题路由。
- [XMP Open API说明](references/07-open-api/source-help-xmp-mobvista-com-docs-open-api-desc.md): 支持 Open API 总入口说明。
- [接口请求协议](references/07-open-api/source-help-xmp-mobvista-com-docs-request-protocol.md): 支持请求协议类问题。
- [广告报表API](references/07-open-api/source-help-xmp-mobvista-com-docs-report-api.md): 支持广告报表 API 查询。
- [素材报表API](references/07-open-api/source-help-xmp-mobvista-com-docs-material-report-api.md): 支持素材报表 API 查询。
- [素材库API](references/07-open-api/source-help-xmp-mobvista-com-docs-material-library-api.md): 支持素材库 API 查询。

## Steps Or Location

先看 `XMP Open API说明`，再看 `接口请求协议`。如果你要取报表数据，进入广告报表 API 或素材报表 API；如果你要管理素材库数据，进入素材库 API。

## Verification

在 XMP API 文档中核对具体接口路径、参数、鉴权和返回字段；如果是真实调用报错，需要提供请求路径、错误码和 API 控制台信息。

## Limits

公共文档不能确认你的账号是否开通 API 权限、token 是否有效、调用额度是否足够，或某次请求为什么失败。
