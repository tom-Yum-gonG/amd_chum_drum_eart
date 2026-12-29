# Magi/(ji) connundrum w/ koopdaga on th ematter of oracle: San *J -"boost, bump and stomp"

<code>#   bridge. This exercises the SAME connect -> pubkey-header -> handshake ->
#   bridge path as the interactive shell, minus the TTY:
#     colab new -> substrate check (sshd up) -> `ssh root@... "whoami"` over the
#     bridge -> assert it ran as root on the runtime -> RSA-key rejection ->
#     colab stop -> assert no orphan VM.

# Do not `set -e`: we capture failures explicitly so cleanup always runs.
set -u

# ---------- Part A: offline smoke (always runs, no VM) -----------------------
echo "== A1: colab ssh --help advertises the documented flags =="
HELP="$(uv run colab ssh --help 2>&1)"
echo "$HELP"

fail=0
for needle in "--proxy-mode" "--identity" "--session" "--gpu" "--tpu" "--rm" \
  "Connect to a Colab runtime via SSH"; do
  if ! printf '%s' "$HELP" | grep -q -- "$needle"; then
    echo "FAIL: '$needle' missing from 'colab ssh --help'"
    fail=1
  fi
done

echo "== A2: an unknown session exits 2 with an actionable message (offline) =="
OFFLINE_CFG="$(mktemp -d)/sessions.json"
A2_OUT="$(uv run colab --config "$OFFLINE_CFG" ssh -s ghost-no-such-session 2>&1)"
A2_RC=$?
echo "$A2_OUT"
if [ "$A2_RC" -ne 2 ]; then
  echo "FAIL: expected exit 2 for an unknown session, got $A2_RC"
  fail=1
fi
if ! printf '%s' "$A2_OUT" | grep -q "not found"; then
  echo "FAIL: expected a 'not found' message for an unknown session"
  fail=1
fi</code>
