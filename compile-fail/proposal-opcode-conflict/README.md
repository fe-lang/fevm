# Conflicting opcode proposals

Run this command from this directory with the fevm toolchain.

```sh
fe test --backend native --jobs 4 --filter overlapping_opcode_is_rejected -O 2 .
```

The command exits with status 1. Constant evaluation of
`NO_OPCODE_CONFLICT` fails with `DivisionByZero` because the two revisions
assign different instructions to opcode `0xa7`. This standalone ingot stays
outside fevm's workspace test suite because its test must fail to compile.
