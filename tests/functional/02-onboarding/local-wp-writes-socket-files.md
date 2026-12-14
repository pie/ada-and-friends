# `ada-onboard local-wp` writes the two socket files into a Local site's WordPress root and `LOCAL_WP_PATH` (and `LOCAL_WP=wp` when the repo is inside the root) into `local.env`, never overwriting, notes and skips `LOCAL_WP` when the repo isn't inside the root, refuses with nothing written, gives `manual` instructions off Linux, and `--check` says `ok`, `missing <what>` or `manual`

- Area: 02 Onboarding and refresh (`ada-onboard`); 12 Platforms (bash 3.2, Python 3.8, a CRLF `local.env`)
- Asana: https://app.asana.com/1/100438094841948/project/1204538801343792/task/1220668277675211
- Automate as: none (the Steps block is a self-checking shell script; the repo has no test harness)
- Last run: 11 Dec 2026, 0 failed under bash 5.2, bash 3.2 and Python 3.8 (see the PR)

## Precondition

- This checkout (`REPO`), with the change in its working tree.
- Linux (or the containers in Steps), `git`, `mktemp`, `find`, `cksum`, `comm`, `cmp`. `php` is
  optional (`php -l` on the written socket file, and, with the `mysqli` extension, what the file
  does; `SKIP` without them).
- The script makes its own scratch repos and a scratch `HOME` holding a stand-in
  `~/.config/Local/sites.json` (IDs with `_` and `-`, paths both as `~/Local Sites/<site>` and
  absolute, as Local writes them), each site's `app/public` outside every scratch repo. Every
  scratch repo is outside every site's root too, except case 13's, which sit inside the `nest`
  site's root (and one beside it). It never reads or writes the real `~/.config/Local`, any real
  site or any project's `local.env`.
- No site's `~/.config/Local/run/<ID>` folder exists: the brief says `local-wp` doesn't check the
  site is running, so the socket path is written whether or not the site has ever started. Case 1
  makes a stand-in socket file there for one `php` check and removes it straight after.

## Steps

1. Save the block below as `check.sh` in a scratch folder `S` (not in this repo).
2. Run `REPO=<this checkout> bash "$S/check.sh"`.
3. bash 3.2 (S100):

   ```sh
   docker run --rm -v <this checkout>/plugins/ada:/plugin:ro -v "$S":/s bash:3.2 \
     sh -c 'apk add -q --no-cache git python3 >/dev/null && REPO=/s PLUGIN=/plugin bash /s/check.sh'
   ```

4. Python 3.8 (S101):

   ```sh
   docker run --rm -v <this checkout>/plugins/ada:/plugin:ro -v "$S":/s python:3.8-slim \
     sh -c 'apt-get update -qq && apt-get install -y -qq git >/dev/null && REPO=/s PLUGIN=/plugin bash /s/check.sh'
   ```

   In both containers the user is root, so case 7f (an unreadable `sites.json`) and cases 14a and
   14b (an unwritable root, an unreadable `wp-cli.yml`) print `SKIP`; step 2 runs them.
5. Break it on purpose, each time in a scratch copy of `plugins/ada` run with
   `PLUGIN=<the copy>`:
   - The released code, with no `local-wp`:
     `mkdir /tmp/base && git -C <this checkout> archive origin/next-release plugins/ada | tar -x -C /tmp/base`,
     `PLUGIN=/tmp/base/plugins/ada`. Every exact-output line (`same`), every file and value
     check and every `the message names the root` line FAILs. The lines that check something
     stayed unchanged PASS, and so do the `exit 2`, `nothing written`, `nothing new but the socket
     file` and `no Python traceback` halves of the refusals: an unknown subcommand also exits 2,
     writing nothing.
   - Make the copy's `local-wp` write the socket path as `~/.config/Local/...` instead of the
     expanded `$HOME`: cases 1, 3a, 6b, 6c and 13a FAIL.
   - Make the copy's socket file a plain `ini_set( ... );` with no `file_exists` guard (the file
     before Amendment 3), in the written file and in the `manual` text: cases 1 (the file, and the
     `php` check with no socket there, when php has `mysqli`), 3a, 6b, 6c, 13a and 8a to 8d FAIL.
   - Make it guard on a different path from the one it sets: the same cases FAIL.
   - Make the copy's `local-wp` skip the outside-the-repo rule: cases 7g and 7h FAIL.
   - Make the copy's `local-wp` never print the `not inside` note: cases 1, 2, 3a, 3b, 4a, 4b, 5a,
     5b, 10, 12a, 12b and 13e FAIL, among others.
   - Make it print the note always: cases 13a to 13d and 13g FAIL.
   - Make it compare the repo with the root as a plain string prefix, without a `/` after the
     root: case 13e FAILs. Make it compare with the root as given, not realpath'd: case 13b FAILs.
   - Make it write `LOCAL_WP=wp` even when the note is printed, and print `added`/`kept` for it
     (the behaviour before Amendment 2): cases 1, 2, 3a, 3b, 4a, 4b, 4c, 5a, 5b, 10, 12a, 12b and
     13e FAIL.
   - Make the writer catch only `FileExistsError` (before KG-8 was fixed): cases 14a, 14b and 14c
     FAIL (a traceback, exit 1).

```bash
#!/bin/bash
# ada-onboard local-wp: the two socket files in the site's WordPress root and the local.env lines,
# never overwriting; the lookup in sites.json; the refusals and manual instructions with nothing
# written anywhere; --check's words; local-wp and clock on the same local.env, in both orders;
# LOCAL_WP skipped for a repo outside the root (Amendment 2); the socket file's file_exists guard
# (Amendment 3); a root that can't be written or read exits 2 with no traceback (KG-8).
# Env: REPO (this checkout), PLUGIN (default $REPO/plugins/ada). PASS/FAIL per check; exit 1 if any.
set -u
REPO=${REPO:-$(git rev-parse --show-toplevel)}
PLUGIN=${PLUGIN:-$REPO/plugins/ada}
ONB=$PLUGIN/bin/ada-onboard
[ -f "$ONB" ] || { echo "SETUP FAIL: no $ONB"; exit 2; }
[ "$(uname -s)" = Linux ] || { echo "SETUP FAIL: run on Linux, or in the containers in Steps"; exit 2; }
W=$(mktemp -d "${TMPDIR:-/tmp}/onboard-localwp.XXXXXX") && W=$(cd "$W" && pwd -P) || exit 2
O=$(mktemp -d "${TMPDIR:-/tmp}/onboard-localwp-out.XXXXXX") || exit 2   # outputs, outside $W
echo "info: $(bash --version | head -1)"
echo "info: $(python3 --version 2>&1)"
fails=0
pass() { echo "PASS $1"; }
fail() { echo "FAIL $1"; fails=$((fails+1)); }
t() { tn=$1; shift; if "$@" >/dev/null 2>&1; then pass "$tn"; else fail "$tn"; fi; }
not() { ! "$@"; }
L() { printf '%s\n' "$@"; }

# A local.env value as ada-clock's parser reads it (API.md, ada-clock): the last line for the key
# wins; "..." or '...' quotes come off, with an optional " # comment" after them; otherwise the
# value ends at whitespace followed by #, trailing space trimmed; a <...> value is empty; a CR at
# the end of a line is dropped.
RE_SKIP='^[[:space:]]*(#|$)'
RE_KV='^[[:space:]]*([A-Z_]+)[[:space:]]*=[[:space:]]*(.*)$'
RE_DQ='^"([^"]*)"([[:space:]]+#.*)?[[:space:]]*$'
RE_SQ="^'([^']*)'([[:space:]]+#.*)?[[:space:]]*\$"
envval() {
  v=''
  if [ -f "$1" ]; then
    while IFS= read -r line || [ -n "$line" ]; do
      line=${line%$'\r'}
      [[ $line =~ $RE_SKIP ]] && continue
      [[ $line =~ $RE_KV ]] || continue
      [ "${BASH_REMATCH[1]}" = "$2" ] || continue
      val=${BASH_REMATCH[2]}
      if [[ $val =~ $RE_DQ ]] || [[ $val =~ $RE_SQ ]]; then val=${BASH_REMATCH[1]}
      else val=${val%%[[:space:]]#*}; val=${val%"${val##*[![:space:]]}"}; fi
      case $val in '<'*'>') val='' ;; esac
      v=$val
    done < "$1"
  fi
  printf '%s' "$v"
}
is() { test "$(envval "$ENV" "$1")" = "$2"; }            # KEY reads as value
endsnl() { [ -s "$1" ] && [ -z "$(tail -c 1 "$1")" ]; }    # last byte is a newline
nlines() { { wc -l < "$1"; } 2>/dev/null | tr -d ' '; }
prefix() { c=$(wc -c < "$2" | tr -d ' '); head -c "$c" "$1" | cmp -s - "$2"; }  # $1 starts with $2
outhas() { printf '%s\n' "$OUT" | grep -Fxq -- "$1"; }
hasnote() { printf '%s\n' "$OUT" | grep -q '^note: this repo is not inside '; }
names() { { printf '%s\n' "$OUT"; cat "$O/err"; } | grep -qF -- "$1"; }
nowpline() { not grep -qE '^[[:space:]]*LOCAL_WP[[:space:]]*=' "$ENV"; }  # no LOCAL_WP line (LOCAL_WP_PATH isn't one)
flat() { tr '\t\r\n' '   ' | tr -s ' '; }   # every run of whitespace, line breaks too, as one space

# Snapshots of everything under $W but .git folders: paths and checksums.
snap() {
  find "$W" -name .git -prune -o -print 2>/dev/null | LC_ALL=C sort > "$O/$1.paths"
  find "$W" -name .git -prune -o -type f -exec cksum {} + 2>/dev/null | LC_ALL=C sort > "$O/$1.sums"
}
nothing_written() { snap after; cmp -s "$O/before.paths" "$O/after.paths" && cmp -s "$O/before.sums" "$O/after.sums"; }
new_paths() { snap after; LC_ALL=C comm -13 "$O/before.paths" "$O/after.paths"; }

SOCKF=wp-cli-local-socket.php; YML=wp-cli.yml
NEXT='next: start the site in Local, then run wp from this repo'                  # the repo inside the root
nextin() { printf 'next: start the site in Local, then run wp in %s' "$1"; }      # Amendment 2: not inside
notein() { printf "note: this repo is not inside %s, so wp run here won't find the site" "$1"; }  # Amendment 1
SKIPWP='skipped  LOCAL_WP'                                                         # Amendment 2
# Amendment 3: the socket file's one statement, whitespace flattened (any layout of it passes)
guard() { printf "if ( file_exists( '%s' ) ) { ini_set( 'mysqli.default_socket', '%s' ); }" "$1" "$1"; }

# --- The stand-in Local install ------------------------------------------------------------------
HL=$W/home; LOC=$HL/.config/Local; SITES="$HL/Local Sites"; mkdir -p "$LOC"
root() { printf '%s' "$SITES/$1/app/public"; }
mkroot() { mkdir -p "$1/wp-content"; printf '<?php\n' > "$1/wp-config.php"; }
for s in shop abs twin badid other pre via chk nest ro unr dang; do mkroot "$(root "$s")"; done
mkroot "$W/elsewhere/app/public"                                  # a WordPress root no site has
ID_SHOP=Sh0p_bC12; ID_ABS=Ab5-xY9_z; ID_T1=Tw1nAaa1; ID_T2=Tw1nBbb2; ID_OTHER=0th-rXyZ9
ID_PRE=Pr3_k33p; ID_VIA=V1a-L1nk; ID_CHK=Chk_0k12; ID_NEST=N3st_r00t; BADID='bad id!'
ID_RO=R0nly_01; ID_UNR=Unr34d-1; ID_DANG=D4ngl3_1
# Roots inside a repo: RI/sub/app/public inside repo RI; RT is itself a repo's toplevel.
RI=$W/inrepo; mkdir -p "$RI/.claude/team"; mkroot "$RI/sub/app/public"
RT=$W/top/app/public; mkroot "$RT"; mkdir -p "$RT/.claude/team"
for g in "$RI" "$RT"; do
  git -C "$g" init -q && git -C "$g" -c user.name=t -c user.email=t@example.com commit -q --allow-empty -m init
done
entry() { printf '"%s": {"id": "%s", "name": "%s", "path": "%s", "domain": "%s.local", "services": {"php": {"name": "php", "version": "8.2.27", "type": "lightning", "role": "php"}, "mysql": {"name": "mysql", "version": "8.0.35", "type": "lightning", "role": "db"}}}' "$1" "$1" "$2" "$3" "$2"; }
{ printf '{\n'
  entry "$ID_SHOP" shop "~/Local Sites/shop"; printf ',\n'
  entry "$ID_ABS" abs "$SITES/abs"; printf ',\n'                 # an absolute path, not ~
  entry "$ID_T1" twin "~/Local Sites/twin"; printf ',\n'         # twin: two sites, one folder
  entry "$ID_T2" twin2 "$SITES/twin"; printf ',\n'
  entry "$BADID" badid "~/Local Sites/badid"; printf ',\n'       # an ID outside ^[A-Za-z0-9_-]+$
  entry "$ID_OTHER" other "~/Local Sites/other"; printf ',\n'
  entry "$ID_PRE" pre "~/Local Sites/pre"; printf ',\n'
  entry "$ID_VIA" via "~/Local Sites/via"; printf ',\n'
  entry "$ID_CHK" chk "~/Local Sites/chk"; printf ',\n'
  entry "$ID_NEST" nest "~/Local Sites/nest"; printf ',\n'      # case 13: repos inside its root
  entry "$ID_RO" ro "~/Local Sites/ro"; printf ',\n'            # case 14: a root that can't be written
  entry "$ID_UNR" unr "~/Local Sites/unr"; printf ',\n'         #   a wp-cli.yml that can't be read
  entry "$ID_DANG" dang "~/Local Sites/dang"; printf ',\n'      #   a wp-cli.yml that is a dangling link
  entry In51de01 inside "$RI/sub"; printf ',\n'
  entry T0pLvl01 top "$W/top"; printf '\n}\n'; } > "$LOC/sites.json"
if command -v python3 >/dev/null; then
  python3 -c 'import json, sys; json.load(open(sys.argv[1]))' "$LOC/sites.json" || echo "STOP the stand-in sites.json isn't JSON"
fi
sockpath() { printf '%s' "$LOC/run/$1/mysql/mysqld.sock"; }

HM=$W/home-no-local;   mkdir -p "$HM/.config"                                   # no ~/.config/Local
HF=$W/home-local-file; mkdir -p "$HF/.config"; : > "$HF/.config/Local"          # a file, not a folder
HE=$W/home-no-sites;   mkdir -p "$HE/.config/Local"                             # Local, no sites.json
HJ=$W/home-bad-json;   mkdir -p "$HJ/.config/Local"; mkroot "$HJ/Local Sites/shop/app/public"
{ printf '{\n'; entry "$ID_SHOP" shop "~/Local Sites/shop"; printf ',\n'; } > "$HJ/.config/Local/sites.json"  # cut short
HU=$W/home-unreadable; mkdir -p "$HU/.config/Local"; mkroot "$HU/Local Sites/shop/app/public"
{ printf '{\n'; entry "$ID_SHOP" shop "~/Local Sites/shop"; printf '\n}\n'; } > "$HU/.config/Local/sites.json"
FAKE=$W/fakebin; mkdir -p "$FAKE"; printf '#!/bin/sh\necho Darwin\n' > "$FAKE/uname"; chmod +x "$FAKE/uname"
P=$PATH; PF=$FAKE:$PATH

# --- Running it ----------------------------------------------------------------------------------
n=0
repoat() {  # repoat <folder>: a scratch repo there; sets R, ENV and CWD; .claude/team exists, local.env doesn't
  R=$1; mkdir -p "$R/.claude/team"
  git -C "$R" init -q && git -C "$R" -c user.name=t -c user.email=t@example.com commit -q --allow-empty -m init
  ENV=$R/.claude/team/local.env; CWD=$R
}
newrepo() { n=$((n+1)); repoat "$W/repo$n"; }  # a scratch repo outside every site's root
envrepo() { newrepo; L 'LOCAL_URL=https://scratch.test' > "$ENV"; }
keep() { cp "$ENV" "$O/orig$n"; ORIG=$O/orig$n; }
lw() {  # lw <home> <PATH> <args...>: ada-onboard local-wp in $CWD; sets OUT and RC
  h=$1; p=$2; shift 2
  OUT=$(cd "$CWD" && HOME=$h PATH=$p bash "$ONB" local-wp "$@" 2>"$O/err"); RC=$?
}
oc() {  # oc <home> <PATH> <args...>: ada-onboard clock in $CWD
  h=$1; p=$2; shift 2
  OUT=$(cd "$CWD" && HOME=$h PATH=$p bash "$ONB" clock "$@" 2>"$O/err"); RC=$?
}
show() { echo "      exit $RC; stdout:"; printf '%s\n' "$OUT" | sed 's/^/        /'; sed 's/^/      stderr: /' "$O/err"; }
same() {  # same <name> <exit> <expected stdout>: that exit and exactly that stdout
  if [ "$RC" = "$2" ] && [ "$OUT" = "$3" ]; then pass "$1"; else fail "$1"; show; fi
}
refused() {  # refused <name> <home> <PATH> <root the message names, or -> <args...>
  name=$1; h=$2; p=$3; nm=$4; shift 4
  snap before; lw "$h" "$p" "$@"
  if [ "$RC" = 2 ]; then pass "$name: exit 2"; else fail "$name: exit 2"; show; fi
  if nothing_written; then pass "$name: nothing written anywhere"; else
    fail "$name: nothing written anywhere"; LC_ALL=C diff "$O/before.paths" "$O/after.paths" | sed 's/^/      /' | head -10; fi
  [ "$nm" = - ] || t "$name: the message names the root" names "$nm"
}
partial() {  # partial <name> <root>, after snap before and lw: exit 2 naming the root, no traceback;
             # nothing new but the socket file, which the output names if it was written; no
             # existing file changed; local.env byte-identical (KG-8, Ada's decision)
  name=$1; rt=$2
  if [ "$RC" = 2 ]; then pass "$name: exit 2"; else fail "$name: exit 2"; show; fi
  t "$name: the message names the root" names "$rt"
  t "$name: no Python traceback" not names Traceback
  np=$(new_paths)
  if [ -z "$np" ] || [ "$np" = "$rt/$SOCKF" ]; then pass "$name: nothing new but the socket file"; else
    fail "$name: nothing new but the socket file"; printf '%s\n' "$np" | sed 's/^/      /' | head -10; fi
  [ -z "$np" ] || t "$name: the output names the socket file it wrote" names "$rt/$SOCKF"
  t "$name: no existing file changed" sh -c 'grep -vF -- "$3" "$1" | cmp -s - "$2"' _ "$O/after.sums" "$O/before.sums" "$rt/$SOCKF"
  t "$name: local.env byte-identical" cmp -s "$ENV" "$ORIG"
}
manual_case() {  # manual_case <name> <home> <PATH> <args...>: exit 3, manual + both files, nothing written
  name=$1; h=$2; p=$3; shift 3
  snap before; lw "$h" "$p" "$@"
  if [ "$RC" = 3 ] && [ "$(printf '%s\n' "$OUT" | head -1)" = manual ]; then pass "$name: exit 3, first line manual"; else fail "$name: exit 3, first line manual"; show; fi
  t "$name: the socket file's ini_set inside file_exists, both on <socket path> (Amendment 3)" \
    sh -c 'printf "%s\n" "$1" | tr "\t\r\n" "   " | tr -s " " | grep -qF -- "$2"' _ "$OUT" "$(guard '<socket path>')"
  t "$name: the wp-cli.yml require naming $SOCKF" sh -c 'printf "%s\n" "$1" | grep -q "require" && printf "%s\n" "$1" | grep -qF "$2"' _ "$OUT" "$SOCKF"
  t "$name: nothing written anywhere" nothing_written
}
checkcase() {  # checkcase <name> <home> <PATH> <exit> <the one line>: --check, nothing written
  snap before; lw "$2" "$3" --check
  same "$1: '$5', exit $4" "$4" "$5"; t "$1: nothing written anywhere" nothing_written
}
sock_ok() {  # sock_ok <root> <id>: <?php; the ini_set on the absolute socket path, inside file_exists
             # on the same path; one ini_set in the file; no ~
  f=$1/$SOCKF
  [ -f "$f" ] && [ "$(head -c 5 "$f")" = '<?php' ] || return 1
  flat < "$f" | grep -qF -- "$(guard "$(sockpath "$2")")" || return 1
  [ "$(grep -o 'ini_set' "$f" | wc -l | tr -d ' ')" = 1 ] && not grep -q '~' "$f"
}
yml_requires() {  # the file's require key lists wp-cli-local-socket.php (flow or block list)
  awk -v f="$SOCKF" '
    /^require:/ { inreq = 1; if (index($0, f)) found = 1; next }
    inreq && /^[[:space:]]*-/ { if (index($0, f)) found = 1; next }
    { inreq = 0 }
    END { exit !found }' "$1"
}

RS=$(root shop)

# 1. First run, the repo outside the root: both files added in the root, LOCAL_WP_PATH added,
#    LOCAL_WP skipped, the next line names the root; nothing else written
newrepo; snap before; lw "$HL" "$P" "$RS"
same "1 first run: added, added, the repo note, LOCAL_WP_PATH added, LOCAL_WP skipped, next: run wp in the root" 0 \
  "$(L "added  $RS/$SOCKF" "added  $RS/$YML" "$(notein "$RS")" "added    LOCAL_WP_PATH=$RS" "$SKIPWP" "$(nextin "$RS")")"
t "1 only the two files and local.env written" test "$(new_paths)" = "$(L "$RS/$SOCKF" "$RS/$YML" "$ENV" | LC_ALL=C sort)"
t "1 socket file: <?php and $(guard "$(sockpath "$ID_SHOP")") (absolute, no ~, one ini_set)" sock_ok "$RS" "$ID_SHOP"
t "1 wp-cli.yml: require lists $SOCKF" yml_requires "$RS/$YML"
if command -v php >/dev/null; then
  t "1 php -l on the socket file" php -l "$RS/$SOCKF"
  if php -r 'exit(extension_loaded("mysqli") ? 0 : 1);' 2>/dev/null; then
    GET='ini_set("mysqli.default_socket", "/before"); include $argv[1]; echo ini_get("mysqli.default_socket");'
    t "1 php: no socket at the path, the setting is left alone (Amendment 3)" \
      sh -c '[ -f "$1" ] && [ "$(php -r "$2" "$1" 2>/dev/null)" = /before ]' _ "$RS/$SOCKF" "$GET"
    SP=$(sockpath "$ID_SHOP"); mkdir -p "${SP%/*}"; : > "$SP"
    t "1 php: a socket at the path, the setting is that path" test "$(php -r "$GET" "$RS/$SOCKF" 2>/dev/null)" = "$SP"
    rm -rf "$LOC/run"
  else echo "SKIP 1 php: what the socket file does (no mysqli extension)"; fi
else echo "SKIP 1 php -l and what the socket file does (no php)"; fi
t "1 local.env reads LOCAL_WP_PATH=<root>" is LOCAL_WP_PATH "$RS"
t "1 local.env has no LOCAL_WP line (Amendment 2)" nowpline
t "1 local.env: one line" sh -c '[ "$1" = 1 ]' _ "$(nlines "$ENV")"
t "1 local.env ends in a newline" endsnl "$ENV"

# 2. The same again: everything kept, nothing changes anywhere
snap before; lw "$HL" "$P" "$RS"
same "2 second run: kept, kept, the repo note, kept LOCAL_WP_PATH, LOCAL_WP skipped, next: run wp in the root" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "kept     LOCAL_WP_PATH" "$SKIPWP" "$(nextin "$RS")")"
t "2 both files and local.env byte-identical, nothing else written" nothing_written

# 3. Files already in the root are never changed
RP=$(root pre)
printf 'path: .\ncolor: false\n' > "$RP/$YML"; cp "$RP/$YML" "$O/yml3a"
newrepo; lw "$HL" "$P" "$RP"
same "3a a wp-cli.yml without the require: kept, the require note, then the repo note" 0 \
  "$(L "added  $RP/$SOCKF" "kept   $RP/$YML" "note: add $SOCKF to the require list in $RP/$YML" "$(notein "$RP")" "added    LOCAL_WP_PATH=$RP" "$SKIPWP" "$(nextin "$RP")")"
t "3a wp-cli.yml byte-identical" cmp -s "$RP/$YML" "$O/yml3a"
t "3a socket file added with the site's socket path" sock_ok "$RP" "$ID_PRE"
rm -f "$RP/$SOCKF" "$RP/$YML"
printf 'require:\n  - other.php\n  - %s\n' "$SOCKF" > "$RP/$YML"; cp "$RP/$YML" "$O/yml3b"
printf "<?php ini_set( 'mysqli.default_socket', '/old/mysqld.sock' );\n" > "$RP/$SOCKF"; cp "$RP/$SOCKF" "$O/sock3b"
newrepo; lw "$HL" "$P" "$RP"
same "3b both there (an old unguarded socket file; a yml that requires it): kept, kept, no require note, the repo note" 0 \
  "$(L "kept   $RP/$SOCKF" "kept   $RP/$YML" "$(notein "$RP")" "added    LOCAL_WP_PATH=$RP" "$SKIPWP" "$(nextin "$RP")")"
t "3b socket file byte-identical (not rewritten, even with an old path and no guard)" cmp -s "$RP/$SOCKF" "$O/sock3b"
t "3b wp-cli.yml byte-identical" cmp -s "$RP/$YML" "$O/yml3b"

# 4. local.env: a value already there is kept; no existing line changes
newrepo; L '# mine' 'LOCAL_URL=https://scratch.test' "LOCAL_WP='wp --path=/srv/custom'" > "$ENV"; keep
lw "$HL" "$P" "$RS"
same "4a LOCAL_WP already set, the repo outside the root: LOCAL_WP_PATH added, LOCAL_WP skipped" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "added    LOCAL_WP_PATH=$RS" "$SKIPWP" "$(nextin "$RS")")"
t "4a old lines untouched (only appended to)" prefix "$ENV" "$ORIG"
t "4a one line added" sh -c '[ "$1" = 4 ]' _ "$(nlines "$ENV")"
t "4a still reads LOCAL_WP=wp --path=/srv/custom" is LOCAL_WP 'wp --path=/srv/custom'
t "4a other keys unchanged" grep -Fxq 'LOCAL_URL=https://scratch.test' "$ENV"
newrepo; L 'LOCAL_URL=https://scratch.test' "LOCAL_WP_PATH=\"<the site's app/public>\"" 'LOCAL_WP=' > "$ENV"; keep
lw "$HL" "$P" "$RS"
same "4b a <placeholder> LOCAL_WP_PATH counts as missing: added; an empty LOCAL_WP is still skipped" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "added    LOCAL_WP_PATH=$RS" "$SKIPWP" "$(nextin "$RS")")"
t "4b old lines untouched" prefix "$ENV" "$ORIG"
t "4b one line added" sh -c '[ "$1" = 4 ]' _ "$(nlines "$ENV")"
t "4b reads the added LOCAL_WP_PATH (the appended line wins)" is LOCAL_WP_PATH "$RS"
t "4b LOCAL_WP still reads empty" is LOCAL_WP ''
newrepo; printf 'LOCAL_URL=https://scratch.test' > "$ENV"; keep
lw "$HL" "$P" "$RS"
t "4c no trailing newline: exit 0" test "$RC" = 0
t "4c line 1 intact (not joined to an added line)" test "$(sed -n 1p "$ENV")" = 'LOCAL_URL=https://scratch.test'
t "4c two lines (LOCAL_WP_PATH added, LOCAL_WP skipped), ending in a newline" sh -c '[ "$1" = 2 ] && [ -z "$(tail -c 1 "$2")" ]' _ "$(nlines "$ENV")" "$ENV"

# 5. No argument: LOCAL_WP_PATH from local.env; with neither, exit 2
newrepo; L "LOCAL_WP_PATH=\"$RS\"" > "$ENV"; keep
lw "$HL" "$P"
same "5a no argument: the root from local.env (quoted, with a space)" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "kept     LOCAL_WP_PATH" "$SKIPWP" "$(nextin "$RS")")"
t "5a local.env byte-identical" cmp -s "$ENV" "$ORIG"
newrepo; printf 'LOCAL_URL=https://scratch.test\r\nLOCAL_WP_PATH=%s\r\n' "$RS" > "$ENV"; keep
lw "$HL" "$P"
same "5b no argument, a CRLF local.env" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "kept     LOCAL_WP_PATH" "$SKIPWP" "$(nextin "$RS")")"
t "5b local.env byte-identical" cmp -s "$ENV" "$ORIG"
newrepo; L "LOCAL_WP_PATH=$RS" 'LOCAL_WP_PATH=' > "$ENV"
refused "5c no argument, the last LOCAL_WP_PATH line empty" "$HL" "$P" -
newrepo; L "LOCAL_WP_PATH=<the site's app/public>" > "$ENV"
refused "5d no argument, LOCAL_WP_PATH a <placeholder>" "$HL" "$P" -
newrepo
refused "5e no argument, no local.env" "$HL" "$P" -
t "5e local.env not created" test ! -e "$ENV"

# 6. The lookup: ~ expanded, an absolute path in sites.json, a root reached through a link
newrepo; lw "$HL" "$P" '~/Local Sites/shop/app/public'
t "6a a ~ root: exit 0" test "$RC" = 0
t "6a LOCAL_WP_PATH is the expanded root" is LOCAL_WP_PATH "$RS"
t "6a the printed paths are expanded" outhas "kept   $RS/$SOCKF"
t "6a no ~ folder made" test ! -e "$R/~" -a ! -e "$W/~"
RA=$(root abs)
newrepo; lw "$HL" "$P" "$RA"
t "6b a site with an absolute path in sites.json: exit 0" test "$RC" = 0
t "6b its socket file holds its own ID" sock_ok "$RA" "$ID_ABS"
t "6b its wp-cli.yml requires the socket file" yml_requires "$RA/$YML"
ln -s "$SITES/via" "$W/via-link"
newrepo; lw "$HL" "$P" "$W/via-link/app/public"
t "6c a root through a symlink (realpath'd): exit 0" test "$RC" = 0
t "6c the socket file in the site's folder holds its ID" sock_ok "$(root via)" "$ID_VIA"

# 7. Refusals: exit 2, the root named, nothing written anywhere
envrepo; refused "7a a root no site has" "$HL" "$P" "$W/elsewhere/app/public" "$W/elsewhere/app/public"
envrepo; refused "7b a root two sites share" "$HL" "$P" "$(root twin)" "$(root twin)"
envrepo; refused "7c a site ID outside ^[A-Za-z0-9_-]+\$" "$HL" "$P" "$(root badid)" "$(root badid)"
envrepo; refused "7d sites.json not JSON" "$HJ" "$P" "$HJ/Local Sites/shop/app/public" "$HJ/Local Sites/shop/app/public"
envrepo; refused "7e no sites.json (~/.config/Local there)" "$HE" "$P" "$RS" "$RS"
if [ "$(id -u)" != 0 ]; then
  chmod 000 "$HU/.config/Local/sites.json"
  envrepo; refused "7f sites.json unreadable" "$HU" "$P" "$HU/Local Sites/shop/app/public" "$HU/Local Sites/shop/app/public"
  chmod 644 "$HU/.config/Local/sites.json"
else echo "SKIP 7f sites.json unreadable (running as root: chmod 000 doesn't stop reading)"; fi
R=$RT; CWD=$RT; ENV=$RT/.claude/team/local.env
refused "7g the root is the repo's toplevel (a site in sites.json)" "$HL" "$P" "$RT" "$RT"
R=$RI; CWD=$RI; ENV=$RI/.claude/team/local.env
refused "7h the root inside the repo (a site in sites.json)" "$HL" "$P" "$RI/sub/app/public" "$RI/sub/app/public"
envrepo; refused "7i a # in the root" "$HL" "$P" - "$SITES/a#b/app/public"
envrepo; refused "7j a newline in the root" "$HL" "$P" - "$(printf '%s\n%s' "$SITES/shop" 'app/public')"
envrepo; refused "7k a <placeholder> root" "$HL" "$P" - "<the site's app/public>"

# 8. Not supported: manual, both files' contents with <socket path>, exit 3, nothing written
envrepo; manual_case "8a no ~/.config/Local" "$HM" "$P" "$RS"
envrepo; manual_case "8b uname says Darwin, ~/.config/Local there" "$HL" "$PF" "$RS"
envrepo; manual_case "8c ~/.config/Local is a file" "$HF" "$P" "$RS"
newrepo; L "LOCAL_WP_PATH=$RS" > "$ENV"; manual_case "8d no argument, LOCAL_WP_PATH in local.env, no ~/.config/Local" "$HM" "$P"

# 9. --check: one line, the first thing missing; writes nothing
RK=$(root chk)
newrepo; checkcase "9a no local.env" "$HL" "$P" 1 "missing LOCAL_WP_PATH"
L "LOCAL_WP_PATH=<the site's app/public>" > "$ENV"; checkcase "9b LOCAL_WP_PATH a <placeholder>" "$HL" "$P" 1 "missing LOCAL_WP_PATH"
L "LOCAL_WP_PATH=$RK" > "$ENV"; checkcase "9c LOCAL_WP_PATH set, neither file" "$HL" "$P" 1 "missing $SOCKF"
printf 'require:\n  - %s\n' "$SOCKF" > "$RK/$YML"; checkcase "9d only wp-cli.yml" "$HL" "$P" 1 "missing $SOCKF"; rm -f "$RK/$YML"
printf '<?php\n' > "$RK/$SOCKF"; checkcase "9e only the socket file" "$HL" "$P" 1 "missing $YML"; rm -f "$RK/$SOCKF"
lw "$HL" "$P"; t "9f set up with local-wp (no argument): exit 0" test "$RC" = 0
checkcase "9f after setup" "$HL" "$P" 0 ok
checkcase "9g set up, uname says Darwin" "$HL" "$PF" 3 manual
checkcase "9h set up, no ~/.config/Local" "$HM" "$P" 3 manual
newrepo; checkcase "9i no local.env, no ~/.config/Local" "$HM" "$P" 3 manual

# 10. From a subfolder: the repo root's local.env
newrepo; mkdir -p "$R/src/deep"; CWD=$R/src/deep; lw "$HL" "$P" "$RS"
t "10 from a subfolder: exit 0" test "$RC" = 0
t "10 the root's local.env written" is LOCAL_WP_PATH "$RS"
t "10 no .claude in the subfolder" test ! -e "$R/src/deep/.claude"
t "10 the repo note (the repo is outside the root)" outhas "$(notein "$RS")"
t "10 LOCAL_WP skipped" outhas "$SKIPWP"
t "10 no LOCAL_WP line" nowpline

# 11. After ada-onboard gitignore: local.env ignored, nothing in the repo to commit
newrepo
(cd "$R" && bash "$ONB" gitignore >/dev/null 2>&1)
git -C "$R" add .gitignore && git -C "$R" -c user.name=t -c user.email=t@example.com commit -q -m ignore
lw "$HL" "$P" "$RS"
t "11 local-wp ran" test "$RC" = 0
t "11 local.env is ignored" git -C "$R" check-ignore -q .claude/team/local.env
t "11 git status clean" test -z "$(git -C "$R" status --porcelain)"

# 12. local-wp and clock on one local.env, in both orders, the repo outside the root
#     12a is Amendment 2's sequence (Claudia's Must Fix 1): local-wp skips LOCAL_WP, then
#     /ada:onboard asks for the developer's command and passes it to clock, which adds it.
DEVWP="wp --path='$RS'"
newrepo; lw "$HL" "$P" "$RS"; keep
oc "$HL" "$P" "LOCAL_WP_PATH=$RS" "LOCAL_WP=$DEVWP"
same "12a local-wp (LOCAL_WP skipped), then clock with the developer's command: the command added" 0 \
  "$(L "added    ADA_CLOCK_ADAPTER=local-linux" "kept     LOCAL_WP_PATH" "added    LOCAL_WP=$DEVWP" "setup: local-linux")"
t "12a reads LOCAL_WP=<the developer's command>, not wp" is LOCAL_WP "$DEVWP"
t "12a lines from local-wp untouched (only appended to)" prefix "$ENV" "$ORIG"
keep; lw "$HL" "$P"
same "12a then local-wp again, no argument: kept, kept, the note, kept, LOCAL_WP skipped" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "kept     LOCAL_WP_PATH" "$SKIPWP" "$(nextin "$RS")")"
t "12a local.env byte-identical" cmp -s "$ENV" "$ORIG"
t "12a still reads the developer's command" is LOCAL_WP "$DEVWP"
newrepo; oc "$HL" "$P" "LOCAL_WP_PATH=$RS" "LOCAL_WP=$DEVWP"; keep
lw "$HL" "$P"
same "12b clock, then local-wp with no argument: LOCAL_WP_PATH kept, LOCAL_WP skipped" 0 \
  "$(L "kept   $RS/$SOCKF" "kept   $RS/$YML" "$(notein "$RS")" "kept     LOCAL_WP_PATH" "$SKIPWP" "$(nextin "$RS")")"
t "12b local.env byte-identical" cmp -s "$ENV" "$ORIG"

# 13. Amendment 1: the repo inside the root, no note and LOCAL_WP=wp; a repo beside it, the note
RN=$(root nest)
repoat "$RN/repo"; snap before; lw "$HL" "$P" "$RN"
same "13a the repo inside the root: added, added, no note, added, added LOCAL_WP=wp, next from this repo" 0 \
  "$(L "added  $RN/$SOCKF" "added  $RN/$YML" "added    LOCAL_WP_PATH=$RN" "added    LOCAL_WP=wp" "$NEXT")"
t "13a only the two files and local.env written" test "$(new_paths)" = "$(L "$RN/$SOCKF" "$RN/$YML" "$ENV" | LC_ALL=C sort)"
t "13a socket file holds the site's ID, guarded" sock_ok "$RN" "$ID_NEST"
t "13a local.env reads LOCAL_WP=wp" is LOCAL_WP wp
ln -s "$SITES/nest" "$W/nest-link"
repoat "$RN/deep er/repo"; lw "$HL" "$P" "$W/nest-link/app/public"
t "13b the root given through a symlink, the repo two folders inside it: exit 0" test "$RC" = 0
t "13b no repo note (realpaths compared)" not hasnote
R=$RN/repo; ENV=$R/.claude/team/local.env; CWD=$W/nest-link/app/public/repo; lw "$HL" "$P" "$RN"
same "13c run from the 13a repo through a symlinked path: kept, kept, no note, kept, kept" 0 \
  "$(L "kept   $RN/$SOCKF" "kept   $RN/$YML" "kept     LOCAL_WP_PATH" "kept     LOCAL_WP" "$NEXT")"
mkdir -p "$RN/repo/src"; CWD=$RN/repo/src; lw "$HL" "$P"
same "13d from a subfolder of the repo inside the root, no argument: no note" 0 \
  "$(L "kept   $RN/$SOCKF" "kept   $RN/$YML" "kept     LOCAL_WP_PATH" "kept     LOCAL_WP" "$NEXT")"
repoat "$RN-repo"; lw "$HL" "$P" "$RN"
same "13e a repo beside the root whose path starts with the root's (app/public-repo): the note, LOCAL_WP skipped" 0 \
  "$(L "kept   $RN/$SOCKF" "kept   $RN/$YML" "$(notein "$RN")" "added    LOCAL_WP_PATH=$RN" "$SKIPWP" "$(nextin "$RN")")"
t "13e no LOCAL_WP line" nowpline
R=$RN/repo; ENV=$R/.claude/team/local.env; CWD=$R; keep
oc "$HL" "$P" "LOCAL_WP_PATH=$RN" "LOCAL_WP=wp"
same "13f the 13a repo, then clock with LOCAL_WP=wp (as /ada:onboard does inside the root): only the adapter added" 0 \
  "$(L "added    ADA_CLOCK_ADAPTER=local-linux" "kept     LOCAL_WP_PATH" "kept     LOCAL_WP" "setup: local-linux")"
t "13f old lines untouched" prefix "$ENV" "$ORIG"
t "13f reads LOCAL_WP=wp" is LOCAL_WP wp
repoat "$RN/g/repo"; L 'LOCAL_URL=https://scratch.test' "LOCAL_WP_PATH=\"<the site's app/public>\"" 'LOCAL_WP=' > "$ENV"; keep
lw "$HL" "$P" "$RN"
same "13g inside the root, a <placeholder> and an empty value count as missing: both added" 0 \
  "$(L "kept   $RN/$SOCKF" "kept   $RN/$YML" "added    LOCAL_WP_PATH=$RN" "added    LOCAL_WP=wp" "$NEXT")"
t "13g old lines untouched" prefix "$ENV" "$ORIG"
t "13g reads the added LOCAL_WP_PATH (the appended line wins)" is LOCAL_WP_PATH "$RN"
t "13g reads LOCAL_WP=wp" is LOCAL_WP wp

# 14. KG-8 (Ada's decision on the review): a root that can't be written, or a kept wp-cli.yml that
#     can't be read: exit 2 naming the root, no traceback. Partial writes are accepted, but only the
#     socket file may be new, and then the output names it; local.env is not touched.
RO=$(root ro); RU=$(root unr); RD=$(root dang)
if [ "$(id -u)" != 0 ]; then
  chmod 555 "$RO"
  envrepo; refused "14a the root not writable" "$HL" "$P" "$RO" "$RO"
  t "14a no Python traceback" not names Traceback
  chmod 755 "$RO"
  printf 'path: .\n' > "$RU/$YML"; cp "$RU/$YML" "$O/yml14b"; chmod 000 "$RU/$YML"
  envrepo; keep; snap before; lw "$HL" "$P" "$RU"
  partial "14b a wp-cli.yml there that can't be read" "$RU"
  chmod 644 "$RU/$YML"
  t "14b wp-cli.yml byte-identical" cmp -s "$RU/$YML" "$O/yml14b"
else echo "SKIP 14a, 14b an unwritable root, an unreadable wp-cli.yml (running as root: chmod doesn't stop it)"; fi
ln -s "$W/no-such.yml" "$RD/$YML"
envrepo; keep; snap before; lw "$HL" "$P" "$RD"
partial "14c wp-cli.yml a dangling symlink" "$RD"
t "14c still a link to the same target; the target not made" \
  sh -c '[ -L "$1" ] && [ "$(readlink "$1")" = "$2" ] && [ ! -e "$2" ] && [ ! -L "$2" ]' _ "$RD/$YML" "$W/no-such.yml"

echo "$fails failed"
chmod -R u+rwX "$W" 2>/dev/null
if [ "$fails" = 0 ]; then rm -rf "$W" "$O"; exit 0; else echo "scratch kept at $W (outputs in $O)"; exit 1; fi
```

## Expected

From the brief (Decisions; Definition of done 1 to 9; Amendments 1 to 3), Ada's decision on KG-8
(`REVIEW-FEEDBACK.md`), `API.md` (`ada-onboard clock`'s lines) and S102, not from running the code:

- `local-wp <root>` on Linux with `~/.config/Local` a folder: the site is the one in `sites.json`
  whose `path` + `/app/public`, `~`-expanded and realpath'd, is the root's realpath. It writes, in
  order, one line each: `added  <root>/wp-cli-local-socket.php` or `kept   <path>`;
  `added  <root>/wp-cli.yml` (its `require` listing `wp-cli-local-socket.php`) or `kept   <path>`,
  then `note: add wp-cli-local-socket.php to the require list in <path>` when a kept one doesn't
  mention it; then, when the repo's git toplevel (realpath'd) is not the root's realpath or under
  it, `note: this repo is not inside <root>, so wp run here won't find the site` (Amendment 1), and
  not when the repo is inside the root, through a symlink or from a subfolder;
  `added    LOCAL_WP_PATH=<root>` / `kept     LOCAL_WP_PATH`; then, with the repo inside the root,
  `added    LOCAL_WP=wp` / `kept     LOCAL_WP` and `next: start the site in Local, then run wp
  from this repo`, and with the repo not inside it (the note printed), `skipped  LOCAL_WP`, no
  `LOCAL_WP` line written whatever `local.env` already holds, and
  `next: start the site in Local, then run wp in <root>` (Amendment 2). Exit 0. Nothing else is
  written; an existing file or `local.env` line never changes.
- The socket file starts `<?php` and holds, laid out in any whitespace,
  `if ( file_exists( '<path>' ) ) { ini_set( 'mysqli.default_socket', '<path>' ); }` with the same
  absolute `<HOME>/.config/Local/run/<ID>/mysql/mysqld.sock` both times, and one `ini_set` only
  (Amendment 3). Under `php`, including it with no file at that path leaves
  `mysqli.default_socket` as it was; with one there, the setting is that path.
- After `local-wp` skipped `LOCAL_WP`, `ada-onboard clock LOCAL_WP_PATH=<root> LOCAL_WP="<command>"`
  prints `added    LOCAL_WP=<command>` and `local.env` reads that command; `local-wp` run again
  keeps it (`skipped  LOCAL_WP`, `local.env` byte-identical). With the repo inside the root,
  `clock ... LOCAL_WP=wp` after `local-wp` adds only `ADA_CLOCK_ADAPTER`.
- With no argument, the root is `LOCAL_WP_PATH` as `ada-clock` reads it (last line wins, empty or
  `<…>` is none). Neither: exit 2, nothing written.
- Exit 2, the root named, nothing written anywhere, for a root no site has, two sites sharing it,
  a site ID outside `^[A-Za-z0-9_-]+$`, a `sites.json` that is missing, unreadable or not JSON, and
  a root that is the repo's toplevel or inside it. Exit 2, nothing written, for a root with a
  newline, a `#` or the `<…>` form (S102).
- KG-8: a root that can't be written (nothing written anywhere), an existing `wp-cli.yml` that
  can't be read, or a `wp-cli.yml` that is a dangling symlink: exit 2, the root named, no Python
  traceback. Only the socket file may have been added, and if it was, the output names it;
  `wp-cli.yml` (or the link) and `local.env` are unchanged.
- Off Linux (no `~/.config/Local` folder, or `uname -s` not `Linux`): first line `manual`, then
  both files' contents with `<socket path>`, the socket file's `ini_set` inside the same
  `file_exists( '<socket path>' )` guard; exit 3; nothing written.
- `--check`: exactly one line. `ok` (exit 0) with `LOCAL_WP_PATH` set and both files in that
  root; `missing LOCAL_WP_PATH`, `missing wp-cli-local-socket.php`, `missing wp-cli.yml` (exit 1),
  the first missing in that order; `manual` (exit 3) off Linux, whatever `local.env` holds. Nothing
  written in any case.
- Every line `PASS` (or `SKIP` where it says), last line `0 failed`, exit 0, under the local bash,
  bash 3.2 and Python 3.8. Each break in step 5 FAILs where it says.

Readings of the brief this script takes (Tess's, in `TEST-PLAN.md`, Escalate): `manual` is the
first line of `local-wp`'s instructions; the require `note:` line comes straight after the `kept`
line for `wp-cli.yml`, and the repo note after it; a missing `sites.json` (with `~/.config/Local`
there) is refused like an unreadable one; off Linux, `--check` prints `manual` even when
`LOCAL_WP_PATH` is missing; `skipped  LOCAL_WP` replaces the `LOCAL_WP` line whether or not
`local.env` already has one; the socket file's guard is checked with its whitespace flattened;
after a KG-8 failure `local.env` is untouched.

## Observe at

stdout and `echo $?`. On a FAIL the scratch folder is kept and named: the case's repo is
`repo<n>`, its `local.env` under `.claude/team/` (case 13's repos are under
`home/Local Sites/nest/app/`); the stand-in sites under `home/Local Sites/`;
`home/.config/Local/sites.json`.

## Regression

- `ada-onboard clock`: `clock-subcommand-writes-local-env.md` in this folder must still pass
  unchanged (the brief: its writer is shared with `local-wp`, its output must not change).
- `local.env` stays git-ignored, and `local-wp` adds nothing the repo would commit (case 11).
- The other scripts in this folder whose block runs `bin/ada-onboard` should be re-run when it
  changes.
