## How to **blacklist** a Mob?
Let's say we wanted to blacklist a zombie.
You would add "ZOMBIE" to the blacklist list as shown here:

```
blacklist:
  - "ZOMBIE"
```

However, if the Mob is not a creature ([here](https://github.com/Tofpu/MobPreventer/wiki/FAQ#how-do-i-know-if-the-mob-is-a-creature-or-not)), such as a chicken. you have to set monsters-only to false as shown here:
```
monsters-only: false
```
And, one last step, run `/mobpreventer reload` and you're done!

---
## How to **whitelist** a Mob?
Let's say we wanted to whitelist a zombie.  
We would flip reverse-blacklist to true as shown here:

```
reverse-blacklist: true
```

we would add "ZOMBIE" to the whitelist list as shown here:

```
  whitelist:
  - "ZOMBIE"
```

However, if the Mob is not a creature ([here](https://github.com/Tofpu/MobPreventer/wiki/FAQ#how-do-i-know-if-the-mob-is-a-creature-or-not)), such as a chicken. you have to set monsters-only to false as shown here:
```
monsters-only: false
```
And, one last step, run `/mobpreventer reload` and you're done!

---

## How do I make this per-world?
Let's say we wanted only the "world" to get affected by the mob changes.  
You would flip per-world to true as shown here:

```
per-world: true
```

Then, we add "world" to the worlds as shown here:

```
  worlds:
  - "world"
```
and, one last step, run `/mobpreventer reload` and you're done!

---

## How do I know if the mob is a creature or not?
You can refer to this [list](https://gist.github.com/nanohard/3cce0fa547e70f33969f5debccab3992) for future reverence!

---

**If you have any more questions, join the [Discord](https://discord.com/invite/saMvytm)!**
