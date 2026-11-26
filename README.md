# 异构 API 网关的局部更新与版本化写回

mask 是外部字段名列表。patch 传显式的 set/null/remove；field 的 refs 是目标字段。服务声明 tx_group；只有同非空 tx_group 的多服务能承诺联合提交。 当 refs 含多个值时，外部值为同序数组。同一 tx_group 承诺为仿真保证。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **mapping**　rev/fields，每个外部名映射 refs 和 allow_null，可给 atomic。
- **source**　service/tx_group/values/versions；versions 是限定到上游字段的版本。
- **read**　view 对应 rev，读取一份视图。
- **patch**　id/view/mask/changes，每项有 op 和（set 时）value。
- **result**　id/service/accepted/conflicts，明确已写与前置冲突的内部字段路径。 结果可以迟到；与未派发或已终结记录不相符的回报仍是可查的历史。
- **restart**　网关重启。
- **inspect**　查看 id 或 view。

## 示例

- partial-update-with-independent-conflict.jsonl
- readable-composite-but-no-atomic-writer.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
