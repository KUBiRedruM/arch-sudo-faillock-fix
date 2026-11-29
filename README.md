
## 🔐𝓐𝓻𝓬𝓱-𝓢𝓾𝓭𝓸-𝓕𝓪𝓲𝓵𝓵𝓸𝓬𝓴-𝓕𝓲𝔁 —When `sudo` Rejects Your 100% Correct Password🛠️

>  💡 “My password is literally `xxx`, `passwd` accepts it, yet `sudo` says `Sorry, try again.` 
    — Here is why it happens and the one-line fix!”💡


---

## 🤯THE PROBLEM: My Password Is Right, So Why Is `sudo` Failing?!🤯

> You run a simple command like `sudo pacman -S hwinfo`, type your exact password (`xxx`), and get hit with:


``` 

[sudo] password for user: xxx
Sorry, try again.
sudo: 3 incorrect password attempts

```

## ❌❌ EVEN WORSE: Changing your password with `passwd` works fine, yet `sudo` still rejects the brand-new password!❌❌ 
>  🔍 Why this happens: On Arch-based Linux distros, 3 failed authentication checks  
   (often triggered in the background or by an accidental `NumLock` toggle) activate 
   `pam_faillock`. Once locked, `sudo` displays `"Sorry, try again."` for 10 minutes
   —even when you enter the exact right password—and `passwd` does not clear that lock!🔍

---

## ✅✅ THE SOLUTION: Instant `faillock` Reset (No Root Needed!)✅✅

>You don't even need `sudo` or `root` access to unlock your own user account on modern Arch Linux. <
 Simply clear your `faillock` timestamps and test `sudo` right away:

```bash
faillock --user $USER --reset && sudo -v
```

### 🎉 WHAT IT DOES🎉:
| ✨ Command✨  | 📝 What It Does📝 | 🔥 Result 🔥 |
| --- | --- | --- |
| `faillock --user $USER --reset` | Clears the 3 locked failure timestamps | 🔓 Unlocks your account immediately🔓 |
| `sudo -v` | Refreshes your `sudo` ticket cleanly | ✅ Accepts your password normally again ✅ |

---

## 🛡️ BONUS TIP: Stop `faillock` From Locking You Out Again🛡️

>If you want to raise the failed-attempt limit from `3` to `10` (or DISABLE lockouts completely!), 
 open '/etc/security/faillock.conf' and edit: the 'deny` line

>>🔧 Increase limit to 10 tries: 'Set deny = 10'🔧 <<
  🚫 Disable lockouts completely: 'Set deny = 0'🚫

<p align="center">
  <b>🐧 Made with ❤️ for 𝓐𝓻𝓬𝓱 𝓛𝓲𝓷𝓾𝔁 Users — 𝓢𝓽𝓪𝔂 𝓤𝓷𝓵𝓸𝓬𝓴𝓮𝓭! ✨🐧</b>
</p>
