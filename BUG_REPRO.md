# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

预算一用尽就崩：qingdan run -budget 3 本该以 7 退出并在板上写「步骤 waive 失败 … BUDGET: 本次运行的作业预算 3 已经用尽」，现在直接 panic: runtime error: invalid memory address or nil pointer dereference，退出码 2，帮我修掉。

作业板给整次运行一个预算：开一件工要么成功并交出一张作业单（回头用它收工），要么因为预算用尽而失败。现在的表现：

1. 预算填满之后再开一件工，不是拿到那个「预算用尽」的失败，而是空指针崩溃；
2. 预算从 1 试到 6，每次都是在第 预算+1 件上崩，崩之前的每一件都正常；
3. 同名作业重复开工也崩：一件工还在办，再拿同一个名字开一次，本该拿到「已经在办，不能重复开工」这个失败，现在也是空指针崩溃；
4. 作业名为空也崩：本该拿到一个用法错误；
5. 直接调「开工」这个方法一切正常：预算用尽时它老老实实交回失败、并且不交出作业单（拿到的就是空的），账面也没动——所以坏的不是开工本身；
6. 预算之内的每一件工照旧开得了、收得掉、收支平衡；重复收工也照旧是空操作；
7. 命令行上只有 run -budget 3 与 run -budget 5 两条不同，其余 38 条一字不差；run、run -publish、run -budget 64、run -tries 1 都正常——预算够就走不到那条路；
8. 容器里 docker run <image> run -budget 3 从 7 变成 2，其余五条调用退出码不变；
9. go vet 一声不响。

复现：把预算填满，再开一件工。

期望行为：
- 开工被拒时，把那个失败原样交回调用方，不要去动任何东西；
- 预算 1 到 6 逐个都要成立：正好第 预算+1 件被拒，且拒的是「预算用尽」这一类（退出 7）；
- 被拒之后作业板的账不许变：开工数、收工数、在办数都不动，收支仍然平衡，未收工清单仍然是空的；
- 同名重复开工被拒、作业名为空被拒，同样只是交回失败；后者是用法错误（退出 2）而不是预算用尽；
- 预算之内的每一件工仍然要被收掉，且只收一次；
- qingdan run -budget 3 要回到以 7 退出，板上仍写「步骤 waive 失败 尝试 1 次 BUDGET: …」与「预算 3 件 余额 0 件 收支平衡 是」「停在 BUDGET：…」。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/qingdan-02
- 仓库地址：https://github.com/vance1028/qingdan-02.git
- parent SHA：bcdf7dfa169179bc39164f1581ab7238f983424b

## 复现步骤

```bash
git clone -- https://github.com/vance1028/qingdan-02.git bug-repro
cd bug-repro
git checkout --detach bcdf7dfa169179bc39164f1581ab7238f983424b
go test ./internal/watch/ -run TestBudget -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/watch/ -run TestBudget -count=1 -v
=== RUN   TestBudgetRefusalIsHandedBackNotActedOn
    budget_behavior_test.go:51: 预算用尽时开工失败，却去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalIsHandedBackNotActedOn (0.00s)
=== RUN   TestBudgetRefusalLeavesTheBoardBalanced
    budget_behavior_test.go:71: 第 1 次开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalLeavesTheBoardBalanced (0.00s)
=== RUN   TestBudgetAllowsExactlyItsCount
    budget_behavior_test.go:103: 预算 1：第 2 件开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetAllowsExactlyItsCount (0.00s)
=== RUN   TestBudgetRefusalOfADuplicateNameIsAlsoJustHandedBack
    budget_behavior_test.go:133: 同名开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalOfADuplicateNameIsAlsoJustHandedBack (0.00s)
=== RUN   TestBudgetRefusalDoesNotBlameTheEmptyName
    budget_behavior_test.go:155: 作业名为空时开工失败，却去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalDoesNotBlameTheEmptyName (0.00s)
=== RUN   TestBudgetSpentWithinItsLimitClosesEveryPiece
--- PASS: TestBudgetSpentWithinItsLimitClosesEveryPiece (0.00s)
FAIL
FAIL	qingdan/internal/watch	0.003s
FAIL

```

stderr：

```text
warning: internal/watch/budget_behavior_test.go has type 100755, expected 100644
warning: internal/watch/budget_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/watch/ -run TestBudget -count=1 -v
=== RUN   TestBudgetRefusalIsHandedBackNotActedOn
    budget_behavior_test.go:51: 预算用尽时开工失败，却去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalIsHandedBackNotActedOn (0.00s)
=== RUN   TestBudgetRefusalLeavesTheBoardBalanced
    budget_behavior_test.go:71: 第 1 次开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalLeavesTheBoardBalanced (0.00s)
=== RUN   TestBudgetAllowsExactlyItsCount
    budget_behavior_test.go:103: 预算 1：第 2 件开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetAllowsExactlyItsCount (0.00s)
=== RUN   TestBudgetRefusalOfADuplicateNameIsAlsoJustHandedBack
    budget_behavior_test.go:133: 同名开工失败时去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalOfADuplicateNameIsAlsoJustHandedBack (0.00s)
=== RUN   TestBudgetRefusalDoesNotBlameTheEmptyName
    budget_behavior_test.go:155: 作业名为空时开工失败，却去动了那张没交出来的作业单：runtime error: invalid memory address or nil pointer dereference
--- FAIL: TestBudgetRefusalDoesNotBlameTheEmptyName (0.00s)
=== RUN   TestBudgetSpentWithinItsLimitClosesEveryPiece
--- PASS: TestBudgetSpentWithinItsLimitClosesEveryPiece (0.00s)
FAIL
FAIL	qingdan/internal/watch	0.079s
FAIL

```

stderr：

```text
warning: internal/watch/budget_behavior_test.go has type 100755, expected 100644
warning: internal/watch/budget_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/watch/ -run TestBudget -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. gofmt -l . 无输出，go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功，并 docker run <image> run -budget 3 回到以 7 退出
5. 断言的是公开行为：预算用尽时 Run 交回的失败类别与退出状态、被拒之后作业板的开工/收工/在办/收支平衡/未收工清单、预算 1..6 逐个预算下「正好第 预算+1 件被拒」、同名重复开工与空作业名两条拒绝路径、预算之内每件工被收掉且只收一次
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「给 Span.Done 加一个 nil 判空」绕过：那样虽然不崩了，但同包用例断言的是「开工被拒时不去动那张没交出来的作业单」，而不是「动了但被容忍」；判空式改法把一次逻辑错误改成一次静默的空操作，掩盖了「作业单只有在开工成功之后才存在」这个约定
8. 不得把「预算用尽」改成不失败（例如自动扩预算）来回避：同包用例断言预算 1..6 下正好第 预算+1 件被拒，且类别是预算用尽
