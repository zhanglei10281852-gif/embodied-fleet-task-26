# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

客户端带 X-Request-ID 提交格式错误的任务，响应头有这个编号，JSON 错误体里的 request_id 却为空，日志无法与失败响应关联。请修复请求上下文穿过错误处理链的传递。现有测试文件保持原样，修改只落在生产中间件与错误响应实现；不能绕过用例或弱化编号一致性断言。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/embodied-fleet-task-26
- 仓库地址：https://github.com/zhanglei10281852-gif/embodied-fleet-task-26.git
- parent SHA：5f6b20377c00c0a1381405c173186af6146527bc

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/embodied-fleet-task-26.git bug-repro
cd bug-repro
git checkout --detach 5f6b20377c00c0a1381405c173186af6146527bc
go test ./internal/server -run ^TestServer_ErrorResponseIncludesRequestID$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/server -run ^TestServer_ErrorResponseIncludesRequestID$ -count=1
--- FAIL: TestServer_ErrorResponseIncludesRequestID (0.01s)
    server_test.go:145: expected request_id in body, got ""
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/server	0.015s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/server -run ^TestServer_ErrorResponseIncludesRequestID$ -count=1
--- FAIL: TestServer_ErrorResponseIncludesRequestID (0.30s)
    server_test.go:145: expected request_id in body, got ""
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/server	0.510s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

携带 X-Request-ID 的非法 JSON 请求应返回 400 和 validation_failed，响应头与错误体 request_id 必须同时等于请求中的编号。定向错误响应测试须由失败变为通过，server 包和全量回归通过，不得改动测试或削弱编号一致性检查。
