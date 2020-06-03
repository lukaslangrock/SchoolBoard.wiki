# How to Configure the appsettings.json File

The appsettings.json file is used to configure individual instances of SchoolBoard and allows you to customize almost every aspect of it.

An example appsettings.json file could look like this:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "Board": {
    "Name": "Main Hallway #1",
    "Heading": "Example School's Infoboard",
    "School": "Example School",
    "Day": "Today",
    "Alerts": true,
    "Exams": true,
    "Representations": true,
    "Timezone": "America/New_York",
    "ShowOSInfo": false
  }
}
```

## Logging

This first section is used to set the **level of detail in which logs are created** by the server.
In most cases it is best to leave it as is, it's really only importnant if you need to troubleshoot issues.

## AllowedHosts

You can use AllowedHosts to set **hostnames which are allowed to host the website**.
This can useful if you host the page on a public server and only want your down to access it. In this case you could set it to `schoolboard.yourdomain.com`. If someone would create a CNAME in their DNS settings which linked to your SchoolBoard instance, the website would not be accessable as the host is different from `schoolboard.yourdomain.com`.

## Board

**This is the section you wan't to edit as it effects the website itself.** Here you can for example change the timezone, heading text, name of the baord and which sources you would like to include.

`Name` sets the display name of the board. This will be shown in the footer.

`Heading` changes the first part of the heading text under the date.

`Day` sets which source will be used. You can set it to `Today` for the plan of the current day, `Tomorrow` for tomorrows plan and `None` to deactivate the SchoolBoard.

`Alerts` turns the colored alerts on the top of the page on or off.

`Exams` turns the exam plan or of off.

`Representations` turn the teacher representation plan on or off.

`Timezone` sets the timezone in which time is displayed on the website. You can use either the Windows or IANA timezone format, but IANA is the recommended format as it's much more easy to read and universal. A list of timezone's can be found [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) (use the _TZ database name_ values).

`ShowOSInfo` turns the OS description string in the footer on or off.