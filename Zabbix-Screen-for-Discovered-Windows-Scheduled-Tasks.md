![Zabbix Screen for Discovered Windows Scheduled Tasks](https://github.com/jaipsharma/Windows-Scheduled-Tasks-Monitoring-via-Zabbix/blob/master/2020-01-21_101951.jpg)Windows Scheduled Tasks Monitoring via Zabbix

Steps are below -

1. Copy the file DiscoverScheduledTasks.ps1 for folder of Zabbix Agent C:\Program Files\Zabbix Agent
1. Change if necessary the $path variable in file DiscoverScheduledTasks.ps1, default is "*", can be "\Microsoft*", etc.
1. In the configuration file of Zabbix Agent add the following parameters:

Timeout=30
UnsafeUserParameters=1
EnableRemoteCommands=1

UserParameter=TaskSchedulerMonitoring[*],powershell -NoProfile -ExecutionPolicy Bypass -File "C:\Program Files\Zabbix Agent\DiscoverScheduledTasks.ps1" "$1" "$2"

1. Verify if your Windows Hosts is enable for execute scripts, if not, run below command in powershell (Admin Mode and Click on Yes ALL):

Set-ExecutionPolicy RemoteSigned

1. Restart the Zabbix Agent

Screenshot:

