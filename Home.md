Welcome to the Remote_driver_task wiki!
HomeTask_Selenium Grid.

1. Download selenium-server-standalone-3.12.0.jar or newer.
2. Download chrome, Firefox and opera drivers.
3. Create folder on Windows and move selenium-server-standalone-3.12.0.jar.
4. Create jsonConfig for hub and node
5. Run selenium hub and node
6. Crate screenshot http://localhost:4444/grid/console.
7. Install OracalVM v.5.2.8 - http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html.
8. Import Ubuntu VM to virtual box (Ubuntu. Ova) à File/Import Appliance. Ubuntu. ova file you can download form - https://yadi.sk/d/sijM_KaI3Vg5sk.
7. Create folder and download selenium-server-standalone-3.12.0.jar.
NOTE: you can use existing folder with files or download.
8. Download chrome, Firefox Linux drivers.
9. Create config file for Linux node.
10. Run node on Linux VM
11. Crate screenshot http://localhost:4444/grid/console.
12. Create tests:
12.1. Go to https://www.globoforce.com/.
12.2. Check that page title is Globoforce | Elevate Workplace Culture and Performance | Globoforce.
13. Create Jenkins JOB for this tests and setup platform/browser as parameter (add browser and platform as parameter in maven). UPDATE: useful tips - https://stackoverflow.com/questions/13245411/how-to-pass-java-code-a-parameter-from-maven-for-testing

**UPDATE!!!!! If you have new updated Windows and nexus (which has been installed instead of checkpoint - linux node can't access to hab. It is expected result). Tests should be executed only on windows node.**