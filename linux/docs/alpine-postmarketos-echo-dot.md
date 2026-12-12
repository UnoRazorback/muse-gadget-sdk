<!--
Copyright (c) Meta Platforms, Inc. and affiliates.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Alpine / postmarketOS (Echo Dot 2nd gen "biscuit") community notes

Running the Linux SDK, voice included, on an Amazon Echo Dot (2nd gen, RS03QR,
codename `biscuit`) under postmarketOS (Alpine, musl libc, OpenRC). This is a
community-tested setup, not an official board support profile. Start with the
standard [Linux installation and pairing instructions](../README.md#install);
these notes cover what differs on a small musl/OpenRC board (quad-core
Cortex-A53, 512 MB RAM).

## Before you install

- **Mind the tiny `/opt`.** On this image `/opt` is a 14.4 MiB partition,
  too small for the default `/opt/musegadget` install. On the tested device
  the SDK lives in a virtualenv at `/var/lib/musegadget-venv` (about 16 MB)
  on the root filesystem.
- **Upgrade `ca-certificates-bundle`** (`doas apk add -u ca-certificates-bundle`)
  and check the clock first, or TLS connections to the Muse service can fail.
- **Disable BlueZ's battery plugin.** In
  `/etc/conf.d/bluetooth`:

  ```sh
  command_args="--noplugin=battery"
  ```

  then `doas rc-service bluetooth restart`.

## Wake word on musl

`linux/wakeword/build.sh` patches ExecuTorch's
`include/torch/headeronly/macros/Macros.h` when it detects musl: the header
forward-declares glibc's `__assert_fail` (`unsigned int line`), which
conflicts with musl's `<assert.h>`. The build includes `<assert.h>` instead
of using the forward declaration. No action is needed beyond running the build
script on the device (or with a musl toolchain).

## Audio: PipeWire, PortAudio and the playback queue

PipeWire resamples between the 24 kHz voice stream, the 16 kHz microphone and
the 48 kHz speaker. On a slow board that drains audio in uneven bursts, which
shows up as crackle (output underflows) or `OSError: audio device playback
queue full`. Give the voice daemon more headroom with environment variables:

| Variable | Value used here | Effect |
|---|---|---|
| `MUSE_PA_LATENCY` | `0.2` | PortAudio stream latency in seconds. Unset keeps PortAudio's default |
| `MUSE_PLAYBACK_QUEUE_FRAMES` | `40` | Playback queue cap, in 40 ms frames. Default is 8 |
| `PIPEWIRE_LATENCY` | `1920/48000` | PipeWire's buffer window, aligned to the same 40 ms |

On the tested device these three are set in the voice daemon,
`/usr/local/bin/musegadget-voice-daemon.py`, which passes them in the
environment of each `voice-call` it starts. That daemon also points PipeWire
at its runtime directory, because OpenRC has no login session:

    ENV["XDG_RUNTIME_DIR"] = "/run/pipewire"
    ENV["PULSE_RUNTIME_PATH"] = "/run/pipewire/pulse"

The installed SDK does not read `MUSE_PA_LATENCY` or
`MUSE_PLAYBACK_QUEUE_FRAMES` itself, so the daemon starts voice calls through
`/usr/local/bin/musegadget-voice-launch.py`. That launcher sets PortAudio's
default latency from `MUSE_PA_LATENCY` and replaces `LiveAudio.write` with a
version whose queue cap is `MUSE_PLAYBACK_QUEUE_FRAMES` frames (40 if unset).
With the change in this branch, `LiveAudio` reads both variables directly and
the launcher is no longer needed for them.

On the Echo Dot these settings took output underflows from 29 to 0 over a
30-second reply without breaking barge-in.

## Services

- `musegadget`: the pairing and command service the installer sets up.
- `musegadget-voice`: the voice daemon (wake word "Hey Muse"), run by
  `supervise-daemon` from `/etc/init.d/musegadget-voice`, which needs
  `musegadget` and starts after the biscuit microphone, PipeWire, ring and
  audio services. Its log is `/var/log/musegadget-voice.log`. It also watches
  the **Action button** (`/dev/input/event0`, the `mt6779-keypad` device,
  `KEY_ASSISTANT`) and drives the **LED ring** by writing to the ring
  daemon's FIFO, `/run/biscuit-ring/control`.

Check both with `rc-service musegadget status` and
`rc-service musegadget-voice status`. After a restart the voice log should
show `Watching Action button on /dev/input/event0` and
`Listening locally for Hey Muse`.
