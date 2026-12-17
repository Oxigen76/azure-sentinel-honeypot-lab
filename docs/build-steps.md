# Build steps

I set up the lab on 8 January 2024 and built the map on 9 January. The steps follow [Josh Madakor's Sentinel lab](https://github.com/joshmadakor1/Sentinel-Lab). The Azure portal has changed since then, so some screens may look different today.

## 1. Expose a Windows VM

I created a Windows 10 Pro VM in the UK South region. For its network security group I removed the default RDP rule and added one inbound rule, named `Danger`, that allows any source, port and protocol.

![Network security group with one inbound rule named Danger, set to Any](../screenshots/01-nsg-allow-any-rule.png)

This is the opposite of good practice. It makes sense only for a disposable honeypot.

## 2. Create the workspace and add Sentinel

I created a Log Analytics workspace, `law-HPlab`, in the VM's resource group and region. I then connected the VM to it and added Microsoft Sentinel.

![Log Analytics workspace creation form with the HPLab resource group and UK South region](../screenshots/02-create-workspace.png)

![Adding Microsoft Sentinel to the law-HPlab workspace](../screenshots/03-add-sentinel.png)

## 3. Check that Windows records failures

I tried to sign in with an account that does not exist, `Dude`, and looked for Event 4625 in the Security log.

![Event 4625, General tab, for account name Dude](../screenshots/04-event-4625-general.png)

## 4. Make the VM reachable

Ping from a Kali machine failed, although the Azure rule allowed everything: 96 packets sent, none received.

![Ping before the change: 100% packet loss](../screenshots/06-ping-blocked.png)

The remaining filter was Windows Defender Firewall on the VM. I opened its settings and changed them, and the next test passed: 24 of 24 packets received.

![Ping after the change: 0% packet loss](../screenshots/07-ping-allowed.png)

## 5. Export failed sign-ins with a location

I ran the tutorial's PowerShell exporter on the VM. It reads new 4625 events, looks up each source address with the ipgeolocation.io API and writes one line per event to `C:\ProgramData\failed_rdp.log`.

The script is not copied here. You can find it in the [tutorial repository](https://github.com/joshmadakor1/Sentinel-Lab). It needs your own API key, which should never be committed.

## 6. Collect the file as a custom log

I uploaded a sample of the file, set the path on the VM and named the table `Failed_RDP_with_Geo_CL`.

![Custom log wizard with the collection path](../screenshots/08-custom-log-path.png)

![Custom log wizard, review step](../screenshots/09-custom-log-review.png)

The first records had arrived by the evening. The rows with `samplehost` come from the tutorial's sample data, and the queries filter them out.

![First records in the custom table](../screenshots/10-first-records.png)

## 7. Extract the fields and draw the map

Each record arrives as one line of text in `RawData`. The query uses `extract` to pull out the fields and `summarize` to count them. I ran it in a Sentinel workbook with the Map visualisation, sized and coloured by `event_count`.

![Sentinel workbook with the query and the map](../screenshots/12-workbook.png)

Query: [01-failed-sign-ins-by-source.kql](../queries/01-failed-sign-ins-by-source.kql)
