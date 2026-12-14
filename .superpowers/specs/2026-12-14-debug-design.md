# What nup decides, by -d and -n

## Why

nup decides a lot by itself: the mode, the layout, the pager, the
highlight and its colors.  When the result is not what is expected
(the colors of the highlight on a dark terminal were hard to read), it
should be possible to see each decision, and the commands it makes,
with -dn, without reading the code.

## Goals

- `-dn` shows every decision of nup and of up.pm, and the commands
  they make, without running them.
- The form is that of mdee: `-d` is a level, repeated (`-dd`); the
  decisions go to stderr as `debug: key=value ...`, and the elements
  of an array one by one as `name: 'value'`; the commands are quoted so
  that they can be pasted into a shell.

## Non-goals

- A debug output of Text::ANSI::Highlight: up.pm tells the style it
  takes, by `background_mode` of the module.
- The trace of the shell (`-x` of mdee).

## Approaches

- A. nup alone: up.pm, which decides the layout and the pager, is not
  seen.
- B. nup and up.pm.  **Chosen** by the user.
- C. B and a debug output in Text::ANSI::Highlight: another
  distribution to release.

## Design

### Options of nup

- `-d`, `--debug`: a level, repeated (`+` of getoptlong, as mdee).
- `-n`, `--dryrun`: print the command which nup runs (`optex ... -Mup
  ... -- ...`), quoted, to stdout, and run nothing.  It is that of now,
  quoted as mdee does (`quote_args`).  The tests read it.

### -d of nup (stderr)

Level 1, the decisions, as `debug: ...`:

- the arguments after the startup file and NUP_OPTS
- the mode, command or file view, and why (`-e`, a file, a command)
- the files, the command and its alias
- textconv: the module, or not, and why
- highlight: the name, whether its command is found, or off
- side by side, paginate, lateral, page number
- LESS and LESSANSIENDCHARS
- `up_opts: '...'` and `column_args: '...'`, one by one

Level 2: the command line too (`debug: optex ...`).

### up.pm

New options, given by nup when it has them: `--debug=N` and
`--dryrun`.

Level 1, the decisions (stderr, `debug: ...`):

- device, the size of the screen or the sheet and where it comes from
  (the terminal, COLUMNS/LINES, ansi2pdf), -w
- pane width, columns, rows, height of a page
- paginate or not (and why: -F, -A with one column), lateral and its
  pane width
- the pager, less and its version, --align-shift, --align-record
- the keys put in LESSKEY_CONTENT
- highlight: the name, whether Text::ANSI::Highlight::IO is found, and
  the style: the one given, or the default for the background
  (`Text::ANSI::Highlight::background_mode`, TERM_BGCOLOR): ajisai or
  hydrangea, loaded only for the debug
- `ac_opts: '...'`, one by one

`--dryrun`: up.pm prints the pipeline which it makes, quoted, to
stdout, and exits before anything runs: `ansicolumn ... FILE \` /
`    | less ...` for file view, `COMMAND ... \` / `    | ansicolumn ...
\` / `    | less ...` for a command, as the -n of mdee.

### -dn

nup prints its decisions (stderr) and its command (stdout), and then
runs it with `--debug=N --dryrun` for up.pm, which prints its
decisions (stderr) and the pipeline (stdout).  Nothing else runs.
Without optex, it says so and stops after the command of nup.

`-n` alone is as now (no up.pm); `-d` alone shows the decisions of
both while it runs.

### --geometry

It runs nothing but ansi2pdf for the size: with -n, the command is
printed as now; with -d, up.pm shows its decisions before the size.

## Left to the builder

- The exact keys of the `debug:` lines, in the manner above.
- The tests: -d lines of nup by -dn in file view and command mode;
  up.pm by `--debug --dryrun` (t/03_up_run.t), the pipeline of both
  modes; -n as now.
- The manual of nup (-d, -n) and of up.pm (--debug, --dryrun).
