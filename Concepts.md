# Concepts

With `tmux`, we have a host (running a tmux server instance), with multiple names sessions. Each sessions has windows (tabs) which can be subdivided into panes.

In WezTerm, we have

* Workspaces. A little bit like sessions, but can transcend multiple domains. See [What are workspace?](https://github.com/wez/wezterm/discussions/2243). A workspace is just a name attached to windows. The GUI will hide windows that are not part of the current workspace. Thus, we can only be in one workspace at a time (unless maybe we run multiple instances of WezTerm). It might be possible to set up different mux servers with distinct names and use them as "projects", see [Wez's comment](https://github.com/wez/wezterm/discussions/1724#discussioncomment-2381988). However, this would require setting up different mux domains in advance, whereas workspaces can be created ad-hoc.
* Domains ("execution domain"). See ["What is domain?"](https://github.com/wez/wezterm/discussions/4324).
* [Multiplexing domains](https://wezfurlong.org/wezterm/multiplexing.html): "a distinct set of windows and tabs". Each tab is in a domain, one window can contain tabs from any number of domains. These seems distinct from "execution domains", see [MuxDomain](https://wezfurlong.org/wezterm/config/lua/MuxDomain/index.html) vs [ExecDomains](https://wezfurlong.org/wezterm/config/lua/ExecDomain.html).
* Window: a GUI window, containing, "Tabs", which can be subdivided into panes
* Tabs: Tab in the GUI, holding one or more panes
* Pane: the things holding an action shell. There's always at least one pane in a tab.

Regarding the local multiplexer:

[Wez](https://github.com/wez/wezterm/discussions/2923#discussioncomment-5347768):

>  I personally do not use local unix domain multiplexing. The performance is much faster when bypassing that and just use the multiplexing that is built right into the gui, rather than making it work harder to "remote" on a local connection. However, if you truly need to be able to quit the gui and re-attach to your local mux, then using unix domain multiplexing is the way to do that.

Do Tabs have domains, or panes? Can I have two panes in the same tab that are in different domains? Note that [`MuxTab`](https://wezfurlong.org/wezterm/config/lua/MuxTab/index.html) does not have [`get_domain_name()`](https://wezfurlong.org/wezterm/config/lua/pane/get_domain_name.html) so it seems indeed like domains are associated with panes, not with tabs. When calling [`SplitPane`](https://wezfurlong.org/wezterm/config/lua/keyassignment/SplitPane.html), the [`SpawnCommand`](https://wezfurlong.org/wezterm/config/lua/SpawnCommand.html) allows to set `domain`. So that should allow to create a split where the new pane is in a different domain than the current pane, within the same tab! TODO: test this out.

Detaching from a domain closes the tabs in that domain (but they persist and reappear when we re-attach to that domain)

You can't "detach" from a workspace. So in that sense, a multiplexing domain actually corresponds more closely to a tmux session. Except we can't create domains without editing the config file (?). See [discussion #5581](https://github.com/wez/wezterm/discussions/5581).

From [#1531](https://github.com/wez/wezterm/issues/1531): "Two or more workspaces may reference the same Pane". Is something that can actually be done? How?

Attaching to a domain that does not exist yet creates a tab in that domain

Here's a possible remote workflow:

* connect to the SSHMUX domain for some particular workstation
* Have two panes: One connected to a tmux session, one with a REPL
* In the tmux session, use slime to send commands to the REPL in the other pane
