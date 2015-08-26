# User Configuration File
## Variables
**Bolded** items are required in the config.
### To_Syslog
* **host** - address of remote syslog address
* port - port that the remote syslog server is currently listening on (defaults to 514)
* **protocol** - protocol you want to communicate to syslog with
* **messageHead** - define what you want to have at the beginning of every message sent to syslog
* **messageFields** - specify what fields you want extract from the alerts and includes in the messages

#### Example:
```TOML
[[Tools.SysLog]]
  name="syslog-tool"
  host="my-syslog-server.weylandyutani.com"
  port=514
  protocol="tcp"
  messageHead="WY rsyslogd: Message from LQMT - "
  messageFields=["indicatorType", "indicator", "action1"]
```