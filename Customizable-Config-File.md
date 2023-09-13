``esp-idf-monitor`` is using [C0 control codes](https://en.wikipedia.org/wiki/C0_and_C1_control_codes#C0_controls) to interact with the console. Characters from the config file are converted to their C0 control codes. Available characters include the English alphabet (A-Z) and special symbols: `[`,`]`,`\`,`^`,`_`. Please note that some characters may not work on all platforms or can be already reserved as a shortcut for something else. Use this feature with caution!


### File Location

The default name for a configuration file is ``esp-idf-monitor.cfg``. First, the same
directory ``esp-idf-monitor`` is being run in is inspected.

If a configuration file is not found here, the current user's OS configuration directory is inspected next:

 - Linux: ``/home/<user>/.config/esp-idf-monitor/``
 - MacOS ``/Users/<user>/.config/esp-idf-monitor/``
 - Windows: ``c:\Users\<user>\AppData\Local\esp-idf-monitor\``

If a configuration file is still not found, the last inspected location is the home directory:

 - Linux: ``/home/<user>/``
 - MacOS ``/Users/<user>/``
 - Windows: ``c:\Users\<user>\``

On Windows, the home directory can be set with the ``HOME`` or ``USERPROFILE`` environment variables.
Therefore, the Windows configuration directory location also depends on these.

A different location for the configuration file can be specified with the ``ESP_IDF_MONITOR_CFGFILE``
environment variable, e.g. ``ESP_IDF_MONITOR_CFGFILE = ~/custom_config.cfg``.
This overrides the search priorities described above.

``esp-idf-monitor`` will read settings from other usual configuration files if no other
configuration file is used.  It will automatically read from ``setup.cfg`` or
``tox.ini`` if they exist.

### Configuration Options

Below is a table listing the available configuration options:

| Option Name                  | Description                                             | Default Value   |
| ---------------------------- | ------------------------------------------------------- | --------------- |
| `menu_key`                   | Key to access the main menu.                            | `T`             |
| `exit_key`                   | Key to exit the monitor.                                | `]`             |
| `chip_reset_key`             | Key to initiate a chip reset.                           | `R`             |
| `recompile_upload_key`       | Key to recompile and upload.                            | `F`             |
| `recompile_upload_app_key`   | Key to recompile and upload just the application.       | `A`             |
| `toggle_output_key`          | Key to toggle the output display.                       | `Y`             |
| `toggle_log_key`             | Key to toggle the logging feature.                      | `L`             |
| `toggle_timestamp_key`       | Key to toggle timestamp display.                        | `I`             |
| `chip_reset_bootloader_key`  | Key to reset the chip to bootloader mode.               | `P`             |
| `exit_menu_key`              | Key to exit the monitor from the menu.                  | `X`             |
| `skip_menu_key`              | Pressing the menu key can be skipped for menu commands. | `False`         |

### Syntax

The configuration file is in .ini file format: it must be introduced by an [esp-idf-monitor] header to be recognized as valid. This section then contains name = value entries. Lines beginning with `#` or `;` are ignored as comments.

```
# esp-idf-monitor.cfg file to configure internal settings of esp-idf-monitor
[esp-idf-monitor]
menu_key = T
exit_key = ]
chip_reset_key = R
recompile_upload_key = F
recompile_upload_app_key = A
toggle_output_key = Y
toggle_log_key = L
toggle_timestamp_key = I
chip_reset_bootloader_key = P
exit_menu_key = X
skip_menu_key = False
```
