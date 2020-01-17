## Not Yet Released - Only starting in Git Graph 1.21.x

### Purpose
Compatibility Reporting is used generate aggregate compatibility information (e.g. 50% of users are using Git >= 2.17). These insights enable Git Graph to utilise the latest features of Visual Studio Code & Git sooner, and to be further tested on the Operating Systems used by most users.

### What's Reported
The version numbers of the installed:
* Git Graph
* Visual Studio Code
* Git
* Operating System

As *only* these four version numbers are reported and stored, it enforces that this process is completely anonymous (as there is no identifiable data involved at any stage), and that it can only be used to produce aggregate compatibility insights.

When designing this reporting mechanism, the bare minimum information was selected to be reported as it provides just enough information to benefit the ongoing development of Git Graph. Although there are many other data-points that would have been nice to have, it was a conscious decision not to report them as they are not strictly necessary.

### What's NOT Reported
At no stage in the Compatibility Reporting Process is *ANY* identifiable or personal data reported or stored (i.e that means no IP Addresses, Machine Id's, Session Id's, or anything else). When considering feasible solutions, alternative existing solutions such as Microsoft's Application Insights (used by Visual Studio Code Telemetry & many extensions) were ruled out as they inherently report identifiable data. Hence it was deemed necessary to create this custom, extension specific approach to ensure the privacy of users was protected.

This also applies to logging on the API Server, as custom logging was configured such that *NO* identifiable or personal data is logged. This is *unlike* typical web server logs, where identifiable data such as IP Addresses are logged.

### Data Use
The collected aggregate version information from Compatibility Reporting will *ONLY* ever be used for the purposes outlined in the "Purpose" section above. It will never shared or sold to any other parties.

### Event Frequency
A single event is generated when the extension is installed, updated and uninstalled (only if compatibility reporting is enabled).

### Event Transfer
Compatibility events are transferred via an API using HTTPS to a secure database.

### Example Event
<details>
  <summary>Install Event</summary>

```
{
    "eventId": "UOdrJt8DwDAKxDhT/o0WPHcTT3t1xXPFpknnKUesCEI=",
    "eventType": 0,
    "to": {
        "extension": "1.21.0",
        "git": "2.17.1",
        "os": "Windows_NT x64 10.0.18362",
        "vscode": "1.41.1"
    }
}
```
Notes:
* `eventId` is a 256 bit cryptographically strong pseudo-random number generated and base64 encoded by the extension when each event is created. It is used to prevent duplicates of an event being reported when network disruptions prevent a successful API request. As it is completely random for each event, there is absolutely no way to correlate any two events (e.g. belonging to the same machine or user).
* `eventType` distinguishes which event has occurred:
    * 0 = Install
    * 1 = Update
    * 2 = Uninstall
    * 3 = Stop (user has disabled compatibility reporting)
    * 4 = Resume (user has re-enabled compatibility reporting)
</details>

### Opting Out
If you do not want Git Graph to report compatibility information (the four version numbers outlined above), it can be disabled using the Extension Setting `git-graph.reportCompatibility`.