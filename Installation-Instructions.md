## Enable WireGuard Debug Logging

### Log to *journald*

As far as I know (based on [WireGuard's documentation](https://www.wireguard.com/quickstart/#debug-info)), a Linux/Unix distribution must have WireGuard as a kernel module in order to emit kernel logs. This should include all mainstream kernels since Linux 5.6 (2020).

The information in WireGuard's documentation does not provide a persistent dynamic logging configuration; i.e., when you reboot, WireGuard kernel logging does not start back up.
Use the following method instead to continue logging even after rebooting.

Create (or modify) `/etc/modprobe.d/wireguard.conf` to contain:

    options wireguard dyndbg

and then have WireGuard run *modprobe* when it initializes its interface.
For example, if the interface is *wg0*, place a PreUp directive into the `/etc/wireguard/wg0.conf`file:

<pre>
[Interface]
Address = ...
<b>PreUp = modprobe wireguard</b>
</pre>

There are other ways to accomplish this, too, like using kernel options, or having `modprobe` run automatically somewhere else. Use a different method if you prefer.

### Log to a file (deprecated)

If you use a Splunk version older than 9.1, you *cannot* use a *journald* input.
In this case, get *journald* to send the events to *rsyslog* and write them to the file `/var/log/wireguard`.
(This was the recommended way method for previous versions of this TA.)
Using *journald* is simpler, so use that method instead if you can.

These instructions assume that your Linux uses *systemd*.
Distributions that use *systemd* by default include Arch Linux, CentOS, CoreOS, Debian, Fedora, Linux Mint, Mageia, Manjaro Linux, openSUSE, Red Hat (RHEL), Solus, SUSE (SLE), and Ubuntu.
Most of these distributions also use *rsyslog*.
If your system uses some other logging daemon, you will have to find another way to get your WireGuard kernel logs into a file.

#### Send *journald* events to *rsyslog*

Edit `/etc/systemd/journald.conf` and add the line:

    ForwardToSyslog=on
  
Restart *journald*:

    systemctl restart systemd-journald

This will send kernel messages to *rsyslog*. Now, we can tell *rsyslog* to send WireGuard messages to a specific file.

#### Configure *rsyslog* to capture WireGuard events to a file

Edit `/etc/rsyslog.conf` and add the line:

    :msg, contains, "wireguard:" /var/log/wireguard;RSYSLOG_FileFormat
    & stop
  
You may want to add a file, maybe `25-wireguard.conf`, containing these lines under `/etc/rsyslog.d/` instead. Your choice may depend on your distribution and your version of *rsyslog* and what you think is neat. My original advice was to use an expression-based filter, but I could not get one to work across the distributions I use, so I have reverted to an old property-based filter. The "`;RSYSLOG_FileFormat`" makes *rsyslog* use an _ISO 8601 timestamp_ with microsecond precision when writing WireGuard events. This is expected by the TA.

Restart rsyslog with the new configuration:

    systemctl restart rsyslog

Now, WireGuard should be producing a `/var/log/wireguard` log file. The events should look like this (from an Ubuntu server):

    2021-09-07T16:47:27.084162-05:00 wgserver kernel: wireguard: wg0: Receiving handshake initiation from peer 4 (97.109.74.206:42418)
    2021-09-07T16:47:27.084343-05:00 wgserver kernel: wireguard: wg0: Sending handshake response to peer 4 (97.109.74.206:42418)
    2021-09-07T16:47:27.084380-05:00 wgserver kernel: wireguard: wg0: Keypair 46027 destroyed for peer 4
    2021-09-07T16:47:27.084408-05:00 wgserver kernel: wireguard: wg0: Keypair 46031 created for peer 4
    2021-09-07T16:47:27.107125-05:00 wgserver kernel: wireguard: wg0: Receiving keepalive packet from peer 4 (97.109.74.206:42418)
    2021-09-07T16:48:18.697292-05:00 wgserver kernel: wireguard: wg0: Sending keepalive packet to peer 4 (97.109.74.206:42418)
    2021-09-07T16:48:51.465200-05:00 wgserver kernel: wireguard: wg0: Sending keepalive packet to peer 4 (97.109.74.206:42418)
    2021-09-07T16:49:23.209223-05:00 wgserver kernel: wireguard: wg0: Sending keepalive packet to peer 4 (97.109.74.206:42418)

If the timestamp is different from the above, the `TIME_FORMAT` for the `wireguard:kernel` source type in `props.conf` will not match. If you specified `RSYSLOG_FileFormat` for your *rsyslog* output file, but your event timestamp is different, please contact this author with details about your distribution.

If you are using a different logging daemon and your syslog format is different, keep in mind that the two things that are required for these logs to be parsed correctly are the timestamp in `%Y-%m-%dT%H:%M:%S.%6N%z` format at the start of the line *and* the presence of "`wireguard:`(space)" before the actual message.

#### Set up log rotation (optional)

If you use *logrotate*, set up log rotation for the new WireGuard log.

Edit `/etc/logrotate.d/syslog` or `/etc/logrotate.d/rsyslog` (or whatever your distribution calls the *rsyslog* configuration file for common logs) to include `/var/log/wireguard`.

## Install the Technology Add-on

### Indexers

Install TA-wg on the indexers. It does not create any indexes. Make sure the index you want to send WireGuard events to exists before configuring the forwarders.

### Search Heads

Install TA-wg on the search heads for search-time field extraction.

### Forwarders

For any host that produces WireGuard logs, install TA-wg.
Add a `local/inputs.conf` with an input stanza that overrides the index whither you want to send WireGuard events.

A typical stanza might look like this:

    [journald://wireguard]
    index = my_wireguard_index

#### New Installations and Upgrades from Version 1.0.0 or Later

If your Linux uses *systemd*, the above *journald* input stanza will be sufficient to ingest WireGuard events once kernel logging is enabled.

#### Upgrades From Versions Prior to Version 1.0.0

1. Upgrade Splunk to version 9.1 to support `[journald://]` inputs.
2. (optional) Stop sending WireGuard kernel messages to syslog.
    1. Remove `ForwardToSyslog=on` from `/etc/systemd/journald.conf`.
    2. Restart `systemd-journald`.
3. Disable the file monitor for WireGuard kernel events (`[monitor:///var/log/wireguard]`).
    1. If there is no `disabled = false` in your `local/inputs.conf`, this should happen automatically.
    2. Adjust the `disabled` setting in `local/inputs.conf` to be `true` if it is set to `false`.
4. Specify the index for the new `[journald://wireguard]` stanza in your 'local/inputs.conf` at the forwarder.

If you are logging to a file and are using Splunk 9.1 or higher, you can probably stop logging WireGuard to a file and use the above `[journald:://wireguard]` input instead.
Otherwise if you need to log to a file, override the monitor input:

    [monitor:///var/log/wireguard]
	disabled = false
    index = my_wireguard_index

As of version 1.0.0, **the file monitor is disabled by default** to prevent duplicating events from both *journald* and log files.
If you have specified the `disabled` setting in your `local/inputs.conf`, you must set it to `true` it to avoid event duplication.

If you want log files ingested instead of getting events directly from *journald*, you must enable the monitor stanza and should disable the *journald* stanza to prevent ingesting duplicate events.
You should only want to do this in environments running versions of Splunk anteceding 9.1 and therefore cannot use *journald* inputs.

#### Non-*systemd* Installations

If your Linux does not use *systemd* and therefore *journald* is unavailable, you must figure out how to send your WireGuard kernel logs to a file (`/var/log/wireguard`), disable the `[journald://wireguard]` input and enable the `[monitor:///var/log/wireguard]` input.
