##What is this

AST 实现：先构建语法树，再执行
simples: |、&&、||、重定向、括号分组

echo hello | grep h > out

WORD echo
WORD hello
PIPE
WORD grep
WORD h
REDIRECT_OUT
WORD out

parse_and()

↓

parse_pipe()

↓

parse_command()

REDIRECT_OUT
│
├── PIPE
│   ├── echo hello
│   └── grep h
│
└── out

execute(node)
{
    if (PIPE)
        execute_pipe(node);

    if (AND)
        execute_and(node);

    if (COMMAND)
        execute_command(node);
}

