# User Configuration File
## Variables
**Bolded** items are required in the config.
### To_CSV
* **file** - path to the directory you want the csv file to be saved to, as well as the desired named of the file. If no file name is provided, a date and time stamp will be used instead.
* **fields** - specify what fields you want extracted from the alerts and included in final csv file.

#### Example
```TOML
[[Tools.CSV]]
  name="anl-csv"
  file="/home/cti_files/lqmt_alerts.csv"
  fields=["indicatorType", "indicator", "detectedTime", "directSource"]
```
Note: The resulting file name always has a time stamp appended to it, so using the above example the final csv file would be named:
```
lqmt_alerts.20150807-110606.csv
```
### To_Syslog
* **host** - address of remote syslog address.
* port - port that the remote syslog server is currently listening on (defaults to 514).
* **protocol** - protocol you want to communicate to syslog with.
* **messageHead** - define what you want to have at the beginning of every message sent to syslog.
* **messageFields** - specify what fields you want extracted from the alerts and included in the sent messages to syslog.

#### Example
```TOML
[[Tools.SysLog]]
  name="syslog-tool"
  host="my-syslog-server.weylandyutani.com"
  port=514
  protocol="tcp"
  messageHead="WY rsyslogd: Message from LQMT - "
  messageFields=["indicatorType", "indicator", "action1"]
```
Example output in syslog:
```
Aug 26 14:23:01 WY rsyslogd: Message from LQMT - indicatorType="IPv4Address" indicator="192.168.1.1" action1="Block"
Aug 26 14:23:01 WY rsyslogd: Message from LQMT - indicatorType="IPv4Address" indicator="192.168.1.2" action1="Block"
Aug 26 14:24:05 WY rsyslogd: Message from LQMT - indicatorType="IPv4Address" indicator="192.168.1.5" action1="Block"
```