# Introduction

+ javasnoop attaches to a running Java process and lets you inspect and modify classes at runtime.
+ Works same-JVM: it hooks into the target through instrumentation so you see real live objects and calls.
+ Classic tool for auditing fat Java clients (applets, Swing apps, legacy services) without recompiling anything.
+ Rare gem for patching behavior mid-session: replace method bodies and observe the effect immediately.# Commands

1. **Launch javasnoop:**
```bash
$ javasnoop
```

2. **Pick a running JVM target:**
+ The GUI lists attachable JVMs; choose the process ID of your Java app.
+ `jps` in a terminal shows the same PID list.

3. **Hook a class and method:**
+ Browse loaded classes, select a method, and add a hook to print args/return values or swap the body.

4. **Re-attach after recompiling the target:**
```bash
$ javasnoop
```

## Options

+ GUI-driven: all hooking and patching happens through its panels; there is no headless CLI mode.
+ Attach usually requires the target JVM started with `-agentlib`-style instrumentation or plain attach support.

## Notes

+ Install on Kali: `apt install javasnoop` (bundled script `javasnoop` on PATH).
+ Install on Arch: not packaged - clone the upstream repo and run its jar after `pacman -S jdk8-openjdk`.
+ Needs a JDK (not JRE) build of Java 8-era targets; newer JVMs may refuse legacy instrumentation.
+ Always snapshot the target JVM state (save hooks as XML) so you can re-run sessions reproducibly.
+ For modern Java use alternatives: Frida (java bridging) or a `-javaagent` you write yourself.
