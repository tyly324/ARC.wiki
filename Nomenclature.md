:sheep: 年大吉

## Principle: 

__*Straight & Simple & Systemic*__

## Nomenclature:

建议采用三段命名规则: `[Input/Output]_[Type]_[Name]`

`[Input/Output]`: 定义module header中signals的输入输出类型。Input简写为小写首字母`i`，Output简写为`o`。

`[Type]`: 定义变量所属类型。目前涵盖三种`con`控制信号，`addr`地址，`data`数据。

`[Name]`: 定义变量名称。一般以简写+首字母大写方式命名。如`Read register 1`写作`RdReg1`。

## Example:

1. 假设ALU的输出信号是名为`ALU result`的数据，即写作`o_data_AluRes`。

2. 假设program counter的输入信号是名为`program counter input`的地址，即写作`i_addr_PC_In`(此处用一个多余的下划线区分两个相连的大写字母)。
