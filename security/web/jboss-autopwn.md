# Introduction

+ jboss-autopwn is a shell-script exploit that targets unauthenticated JBoss JMX consoles (default `/jmx-console/`).
+ It deploys a malicious JSP WAR via the JBoss `MainDeployer` MBean and gives you a remote shell through that JSP.
+ Two flavors shipped by Metasploit/Kali: `jboss-linux` (Linux targets) and `jboss-win` (Windows targets).
+ Requires nothing more than the JMX console being reachable — no credentials needed since the console is exposed without auth.

# Commands

1. **Run against a Linux JBoss target:**
```bash
$ jboss-linux 192.168.1.50 8080
```
+ Positional args: `<target-ip> <target-port>` (8080 is the JBoss HTTP default).

2. **Run against a Windows JBoss target:**
```bash
$ jboss-win 192.168.1.50 8080
```
+ Deploys a JSP webshell suited for Windows paths and enables `cmd.exe` execution.

3. **Interact with the deployed shell:**
+ After the WAR deploys, browse to:
```bash
$ curl http://192.168.1.50:8080/admin/adminconsole.jsp
```
+ Or use the browser — the script prints the exact URL of the deployed JSP.

4. **Verify the JMX console is exposed first:**
```bash
$ curl http://192.168.1.50:8080/jmx-console/ | head
```
+ An unprotected console shows a list of MBeans — no auth prompt.

## Options

+ The scripts are plain bash — edit the target, host, port, and WAR URL in the script header if defaults don't match.
+ Uses `curl` and `wget` under the hood — make sure both are installed.
+ Deploy path is configurable inside the script (`/admin/` by default).

## Notes

+ Almost always found under Kali's `/usr/share/exploitdb/platforms/webapps` or as `jboss-linux/jboss-win` scripts in the `exploitdb` package.
+ JBoss 4.x/5.x with `/jmx-console/HtmlAdaptor` is the sweet spot — 6.x/7.x usually need the `jmx-console` auth or alternate MBean paths.
+ Mitigation for defenders: require authentication on the console and bind it to localhost only.
+ Kali: `apt install exploitdb` (the scripts ship in the Exploit-DB archive under webapps/jboss).
+ Arch: not packaged — copy the scripts from the Exploit-DB archive and `chmod +x`.
