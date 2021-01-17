## You'll Need to Change

* [CMakeLists.txt](../blob/master/CMakeLists.txt):
  * Change the `project-name`.
* [/.vscode/settings.json](../blob/master//.vscode/settings.json):
  * Change `idf.portWin` to the COM port that your device is connected.
  * Change `idf.openOcdConfigs` based on your device.
* [/test/CMakeLists.txt](../blob/master//test/CMakeLists.txt):
  * Change the `component-name` on the test components.
  * Add more components to the test runner, if needed.
* [/components/component_name](../blob/master//components/component_name/):
  * Change the folder name.
  * [CMakeLists.txt](../blob/master//components/component_name/CMakeLists.txt):
    * Add your sources and requires.
  * [Kconfig](../blob/master//components/component_name/Kconfig):
    * Add your configurations or delete the file if not needed.
  * [/private_include](../blob/master//components/component_name/private_include/):
    * [check.h](../blob/master//components/component_name/private_include/check.h):
      * Change `COMPONENT_NAME_TAG` name and value.
      * Change `COMP_NAME_CHECK` name.
    * [config.h](../blob/master//components/component_name/private_include/config.h):
      * Add your configurations or delete the file if not needed.
      * Keep in mind that the names defined on the KConfig file are translated with a `CONFIG_` prefix (i.e.: `COMP_NAME_CONFIG_ONE` -> `CONFIG_COMP_NAME_CONFIG_ONE`).
  * [/test](../blob/master//components/component_name/test/):
    * [CMakeLists.txt](../blob/master//components/component_name/test/CMakeLists.txt):
      * Change the `component_name`.
    * [test.c](../blob/master//components/component_name/test/test.c):
      * Add your tests.
