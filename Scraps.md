## How Does It Work?


## What is It For?

Shell scripts are everywhere. If you need something done _right now_, you fire
up `vim`, pound out a quick script, and run it. Problem solved.

But shell scripts are dangerous. Error handling is tricky, and there is
edge-case behaviour everywhere. Moreover, you are often running these things as
`root`, right? What is to stop you from accidentally running `rm -rf /` (written
as `rm -rf "$SAFE_TO_DELETE_DIR"` in your script) and wiping your server?

Enter Deno. It is scriptish (roots in JavaScript), but not as much as `bash`.
Unlike `bash`, it is type checked and has reasonable and predicatable error
handling.

The most compelling feature to me is the sandbox. Even if I don't make my code
100% hack-proof, the sandbox lets me define bounds around what my program can or
can't do. For the times when I can't test your code, this is very comforting.


# Examples

## Run an Inline Bash Script

Starting with something simple yet useful, this is an example of running a
`bash` script using `runner`.

```ts
const pg = group();
try {
  console.log(
    await runner(emptyInput(), stringOutput())(pg).run({
      cmd: [
        "/bin/bash",
        "--login",
        "-c",
        "echo 'Hello, Deno.'",
      ],
    }),
  );
} finally {
  pg.close();
}
```

Raw `stdin`, `stdout`, and `stderr` from a process are streamed byte data. This
is a simple definition, but it is not very useful. We need to be able to
interpret data differently in different circumstances.

Streamed byte data is the fastest, so if we are just piping bytes from one
process to another, we would use `BytesIterableOutput()` for `stdout` of process
#1 and `BytesIterableInput()` for `stdin` of process #2.

If you have a small amount of data (it can be kept in memory),
`proc.stringInput()` and `proc.stringOutput()` let you work with `string` data.
For text data that is too big to fit in memory, or if you just want to work with
real-time streamed text data, use `proc.stringIterableInput()` and
`proc.stringIterableOutput()`. There is some overhead associated with processing
streamed bytes into text lines, but this is how you will interact with process
input and output much of the time.