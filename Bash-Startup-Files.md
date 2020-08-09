# Bash startup files

The table below shows what files bash executes on startup.

<table>
	<caption>Bash startup files</caption>
	<tr>
		<td></td>
		<th scope="col">Interactive</th>
		<th scope="col">Non-interactive</th>
	</tr>
	<tr>
		<th scope="row">Login</th>
		<td colspan="2"><code>/etc/profile</code> and then first readable of<br><code>~/.bash_profile</code>, <code>~/.bash_login</code>, <code>~/.profile</code></td>
	</tr>
	<tr>
		<th scope="row">Non-login</th>
		<td><code>/etc/bash.bashrc</code> and <code>~/.bashrc</code></td>
		<td><code>$BASH_ENV</code></td>
	</tr>
</table>

To have have login shells too read the shell configuration file
(i.e. because tmux always starts login shells),
create a `.bash_profile` with
```bash
if [ -f "$HOME/.profile" ]; then . "$HOME/.profile"; fi
if [ -f "$HOME/.bashrc" ]; then . "$HOME/.bashrc"; fi
```
Note however that it is then necessary to test if interactive (with `$-`)
before trying to change terminal settings.
