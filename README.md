# Installing NeX OS

This guide is for the person holding the NeX OS pendrive. You do not need to
know Linux. Follow the steps in order.

It takes about **20 minutes**, most of which is waiting.

---

## Before you begin

> ### ⚠️ This erases the whole computer
>
> Everything on the computer's disk is deleted: Windows, programs, documents,
> photos, everything. There is no undo and nothing is kept.
>
> **If anything on that computer matters to anyone, copy it somewhere else
> first.** Do not start until you are certain.

### What you need

| | |
|---|---|
| The NeX OS pendrive | The one you were given |
| The computer | Plugged into power, not on battery |
| Internet | Wi-Fi password, or a network cable |
| Pen and paper | Yes, really — see below |

### Three passwords you will create

Write these down **on paper** before you start, and keep the paper somewhere
that is not this computer.

1. **Disk password** — unlocks the encrypted disk.
2. **Administrator password** — for IT only. The person using this computer
   should never be told it.
3. **The user's password** — for the person who will use the computer daily.

> **If you lose the disk password, the computer cannot be recovered.** Not by
> you, not by IT, not by anyone. The disk is encrypted and there is no back
> door. This is deliberate — it is why a stolen laptop is not a data breach.

---

## Step 1 — Plug in the pendrive

Put the pendrive into a USB port while the computer is **switched off**.

## Step 2 — Start the computer and choose the pendrive

This takes **two different keys**, one after the other. Do not skip to the
second one.

**First — `Esc`.** Press the power button, then immediately start tapping `Esc`,
about once a second. Keep tapping. If you wait until the manufacturer's logo
appears, you have already missed it.

A menu appears on screen. That is the right place.

**Then — `F8`.** From that menu, press `F8` once to open the list of drives.

Choose the entry with **USB** in its name. If two USB entries are listed, pick
the one starting with **UEFI**.

> **`F8` on its own, straight after power, does not work.** It only does
> something once the `Esc` menu is up. This catches people out.
>
> **If the computer starts Windows instead**, you were too slow with `Esc`.
> Shut it down completely and try again, tapping from the moment you press
> power.
>
> **If `Esc` does nothing at all**, the key depends on the make of computer.
> Try these one per attempt: `F12`, `F9`, `F2`, `Del`. Many machines show the
> right key for a second on the very first screen.

## Step 3 — Choose "Install NeX OS"

The screen goes black and a short menu appears, with **Install NeX OS** on it.

It is already selected. Press **Enter**.

## Step 4 — You will see an error message. Ignore it.

A couple of lines appear, the second of which says something like:

```
Error: could not insert "edd": no such device
```

**This is normal and appears on every computer.** Nothing is wrong and nothing
has failed. `edd` is a part of Linux that only works on very old machines, so on
any modern computer it reports that it is not needed — in the bluntest possible
words.

It clears after a few seconds on its own. Do not switch anything off. Just wait.

## Step 5 — The disk password

You are asked for a passphrase for the encrypted disk.

Type the **disk password** from your paper, then type it again to confirm.

Nothing appears as you type — no dots, no stars, no moving cursor. That is
normal on Linux and does not mean the keyboard is dead. Type carefully.

## Step 6 — The administrator password — option `3`

A numbered list appears. Press **`3`**, then Enter.

Type the **administrator password** from your paper, twice.

Then press **`c`** to accept it and return to the numbered list.

> **Do not skip this step.** If this computer has no administrator password,
> nobody can ever fix it — not the person using it, and not you. It cannot be
> added later without reinstalling.

> ### If it says the password is weak
>
> The installer objects to passwords that are too short, too simple, or that
> contain the username. It then asks you to confirm.
>
> **Type `yes` in full** and press Enter. A single `y` is not accepted, which is
> the point at which most people think it has frozen.
>
> But consider not confirming. This password is the only thing standing between
> anyone holding this computer and administrator control of it. Going back and
> choosing a longer one takes ten seconds.

## Step 7 — Create the user — option `4`

Press **`4`**, then Enter.

Enter:

- the **full name** of the person who will use the computer
- a **username** — lowercase, no spaces (`rahim`, not `Rahim Uddin`)
- the **user's password** from your paper, twice

> ### ⚠️ If asked "make this user an administrator" — answer **no**
>
> On a company computer the user is not the administrator. That is the whole
> point of it. Ticking this box has already let someone create extra accounts on
> a machine that was supposed to prevent exactly that.
>
> The question is asked by the installer and cannot be removed from it. Newer
> pendrives undo the damage afterwards, but do not rely on that — answer **no**.

Then press **`c`** to accept it all and return to the numbered list.

> **Do not use the same word for the username and the password**, and do not put
> the username inside the password. `rahim` / `rahim123` counts. The installer
> will stop and make you confirm — type `yes` in full, exactly as in Step 6 —
> but the better answer is a different password. Anyone guessing at this
> computer tries the username first.

## Step 8 — Press `b` to begin

Back at the numbered list, the bottom line reads something like:

```
Please make a selection from the above ['b' to begin installation, 'q' to quit]
```

Press **`b`**, then Enter.

> ### `b` and `c` are not the same
>
> This is the easiest thing to get wrong.
>
> **`c` means continue.** You use it *inside* a screen — after typing the root
> password or filling in the user details, press `c` to accept what you typed
> and go back to the numbered list.
>
> **`b` means begin.** It only works on the numbered list itself, and it starts
> the real installation — the point after which the disk is erased.
>
> If pressing `b` does nothing, you are still inside a screen. Press `c` first
> to get back to the list.

Now wait. The disk is wiped, encrypted and written. **This takes about 10–15
minutes.** The screen may look frozen for long stretches — leave it alone. Do
not switch the computer off.

## Step 9 — Take the pendrive out yourself

When it finishes, the computer restarts on its own.

> **The pendrive does not come out by itself.** Pull it out as soon as the
> screen goes blank, before the computer starts up again.

If you leave it in, the computer starts the **installer** a second time instead
of the system you just installed — you will find yourself looking at Step 3
again and thinking something went wrong. Nothing did. Switch the computer off,
take the stick out, switch it on.

## Step 10 — First start

The computer asks for the **disk password**. Type it and press Enter.

> ### This happens every time, not just today
>
> The disk is encrypted, and this password is what unlocks it. It will be asked
> on **every start**, before the login screen, for as long as the computer is in
> use. That is normal and does not mean anything went wrong.
>
> **So the person using this computer needs the disk password as well as their
> own.** Give it to them. IT should keep a copy too, so a machine is not lost
> when somebody forgets it or leaves.
>
> **Press `TAB` before typing it.** By default the screen shows the password as
> you type — `TAB` switches to hidden. Worth doing in an office.

Then a login screen appears. There is no list of names — **type the username**
you created, press Enter, then the user's password.

## Step 11 — Connect to Wi-Fi

Click the network icon at the top right, choose the network, type the Wi-Fi
password.

The computer will download any updates on its own from this point. Nothing
further is needed from you.

---

## Before you hand the computer over

Check these four things:

- [ ] The user can log in with their own password
- [ ] Wi-Fi connects
- [ ] The browser opens. It will show a **sign-in screen** — that is correct and
      is not a fault. If the person already has a work account, sign in once and
      check a website loads. If they do not, tell IT to create one **before**
      handing the machine over, because there is no other browser on it.
- [ ] You have the disk password and administrator password **on paper**, kept
      somewhere other than this computer
- [ ] The pendrive is out and back in its case

Then give the person **their own password and the disk password** — they need
both to start the computer every morning.

**Do not give them the administrator password.** That one is IT's alone, and it
is the only thing keeping a company machine from being changed by whoever is
sitting at it.

---

## If something goes wrong

**The computer starts Windows every time.**
The boot key is not `Esc` on this machine. See the note in Step 2.

**"No bootable device" or a black screen with a message.**
The pendrive may not be seated properly. Switch off, reseat it, try another USB
port — the ones on the back of a desktop are more reliable than the front.

**It asks for the disk password every single time it starts.**
That is normal — see Step 10. The disk is encrypted and this is how it gets
unlocked. Nothing is wrong and there is nothing to fix.

**The screen has not changed in over 20 minutes during Step 8.**
Wait another 10 minutes before doing anything. Interrupting an install part-way
leaves a computer that will not start at all. If it is still frozen after 30
minutes, switch off and start again from Step 1.

**You forgot to write down a password.**
Stop and start again from Step 1. It costs 20 minutes now. Discovering it later
costs the whole computer.

**You plugged in a pendrive afterwards and nothing happened.**
That is the policy, not a fault — see the last section. There is no window and no
message, which is exactly what makes it look broken.

**The browser opens and immediately closes, over and over.**
IT should run the fix for this; it is a known problem on machines upgraded from
an older version and it is not something to solve at the desk.

---

## What this computer is

NeX OS is built by **NeXbit LTD** for company machines. Some things are
deliberately different from Windows:

- **The person using it cannot install software.** This is not a fault to be
  worked around. Ask IT for anything that is needed.
- **The disk is encrypted.** A stolen or lost machine gives up nothing.
- **Pendrives do not work on this computer at all.** Plug one in and *nothing
  happens* — no window, no icon, no message. The computer is not broken and the
  pendrive is not broken. This is the policy: company files should not be able to
  walk out of the building in somebody's pocket. Keyboards, mice, headsets,
  webcams, printers and phone chargers are all unaffected — it is only storage.
  IT can switch it on for one machine when there is a reason.
- **The system updates itself** and tells the user what changed afterwards.
- **The browser is NeX Browser**, built by NeXbit. It reports nothing about
  anyone to anybody. **It is the only browser on the computer** — there is no
  second one to fall back to.
- **The browser starts locked** and unlocks when the person signs in with their
  work account. If they have not been given one, that is IT's job and takes a
  minute. Do not let them sit stuck: there is nothing they can do from their
  side, and no other browser to use meanwhile.
