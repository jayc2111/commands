# systemD

## dbus unit tests

list of all services:
```sh
dbus-send --print-reply --dest=org.freedesktop.DBus  /org/freedesktop/DBus org.freedesktop.DBus.ListNames
``` 
(see also `busctl tree`, `busctl list --system`)

sending test messages:
```sh
#!/bin/bash

my_dbusSend()
{
    dbus-send --print-reply --dest=$1 /${1//[.]//} $1.$2 $3 1>/dev/null
}

my_dbusSend <namespace> <method> <arg_type>:<arg>
```
or
```
dbus-send --system --print-reply --dest=org.freedesktop.Avahi / org.freedesktop.DBus.Introspectable.Introspect
dbus-send --system --print-reply --dest=org.freedesktop.Avahi / org.freedesktop.Avahi.Server.ResolveAddress int32:-1 int32:-1 string:<ip_addr> uint32:0
```
alternative:
```
busctl call <service> <path> <interface> -- <method> <argument_format_string> <arguments>
busctl call org.freedesktop.Avahi / org.freedesktop.Avahi.Server -- ResolveAddress "iisu" -1 -1 "127.0.0.1" 0

busctl get-property <service> <path> <path_dot> <property_names>
busctl tree <service>
busctl introspect <service> <path>
```


monitoring messages:
```sh
dbus-monitor interface='<namespace>'
dbus-monitor "type='signal',sender='org.gnome.TypingMonitor',interface='org.gnome.TypingMonitor'"
``` 

## links
[creating a timer](https://wiki.archlinux.de/title/Systemd/Timers)  
[add a unit](https://pygobject.readthedocs.io/en/latest/getting_started.html#ubuntu-getting-started)
[DBUS type system](https://dbus.freedesktop.org/doc/dbus-specification.html#type-system)
