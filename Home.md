# SANDBOXIE BUILD INSTRUCTIONS

Please note: there is another ReadMe.txt in the \install\ folder that explains how to create the Sandboxie installers.

1. Sandboxie builds under MS Visual Studio 2015.
2. Install the MS Windows Device Driver Kit (DDK) 7.1.0.
* In the DDK setup, all you need to check is "Build Environments"
3. The VS Solution File, Sandbox.sln, is in the source code root. Open this SLN in Visual Studio.

**Spoon feeding links :**

[WinDDK 7.1](https://www.microsoft.com/en-us/download/details.aspx?id=11800)

Source Projects (in aplhabetical order)

_Note_: the core of Sandboxie are the driver, <ins>SbieDrv</ins>, the service, <ins>SbieSvc</ins>, and the injection DLL, <ins>SbieDll</ins>. Study these projects first.

* Common ([\apps\common](../../../raw/refs/heads/master/apps/common))
  - This builds <ins>common.lib</ins> which is used by the Control and Start projects. It contains some common GUI objects.

* KmdUtil ([\install\kmdutil](../../raw/refs/heads/master/install/kmdutil))
  - Builds <ins>KmdUtil.exe</ins> which is used during the installtion process. E.g. to start/stop the Sbie driver (<ins>SbieDrv.sys</ins>).

* LowLevel ([\core\low](../../raw/refs/heads/master/core/low))
  - Creates <ins>LowLevel.dll</ins> which is used in code injection. <ins>LowLevel.dll</ins> is embeded into <ins>SbieSvc.exe</ins> as a resource (see [core\svc\lowlevel.rc](../../raw/refs/heads/master/core/svc/lowlevel.rc) for more information).

* Parse ([\msgs](../../raw/refs/heads/master/msgs))
  - Creates the Sbie messages files.

* SandboxBITS ([\apps\com\BITS](../../raw/refs/heads/master/apps/com/BITS))
  - Creates <ins>SandboxieBITS.exe</ins> (Background  Intelligent Transfer Service)

* SandboxCrypto ([\apps\com\Crypto](../../raw/refs/heads/master/apps/com/Crypto))
  - Creates <ins>SandboxieCrypto.exe</ins>

* SandboxieInstall ([\install\release](../../raw/refs/heads/master/install/release))
  - Creates the combined x64/x86 installer <ins>SandboxieInstall.exe</ins> by combining the x64 & x86 installer binaries into a RC file.
  - _Note_ : SandboxieInstall is not built during the normal SLN build. It must be built manually after the x64 & x86 installers are completed.

* SandboxRpcSs ([\apps\com\RpcSs](../../raw/refs/heads/master/apps/com/RpcSs))
  - Creates <ins>SandboxieRpcSs.exe</ins>. Sbie's wrapper for the Remote Procedure Call Sub-System).

* SandboxWUAU ([\apps\com\WUAU](../../raw/refs/heads/master/apps/com/WUAU))
  - Creates <ins>SandboxieWUAU.exe</ins>. Sbie's wrapper for the Windows Automatic Update Service (WUAUSERV).

* SbieControl ([\apps\control](../../raw/refs/heads/master/apps/control))
  - Builds <ins>SbieCtrl.exe</ins>. This is the Sandboxie Control app that displays real-time sandboxed application activity.

* SbieIni ([\apps\ini](../../raw/refs/heads/master/apps/ini))
  - Creates <ins>SbieIni.exe</ins>. A utility for querying and updating the <ins>sandboxie.ini</ins> configuration file.

* SboxDcomLaunch ([\apps\com\DcomLaunch](../../raw/refs/heads/master/apps/com/DcomLaunch))
  - Creates <ins>SandboxieDcomLaunch.exe</ins>. 

* SboxDll ([\core\dll](../../raw/refs/heads/master/core/dll))
  - Creates the Sbie injection DLL. This DLL injects into every process running in the sandbox.

* SboxDrv ([\core\drv](../../raw/refs/heads/master/core/drv))
  - Creates the Sbie kernel-mode driver.

* SboxHostDll ([\SboxHostDll](../../raw/refs/heads/master/SboxHostDll))
  - Builds the Sbie host injection DLL. This DLL is injected into host processes that must be redirected into the sandbox.
	Currently, the only app this is used for is MS Office. <ins>SboxHostDll.dll</ins> is injected into <ins>OfficeClickToRun.exe</ins>.

* SboxMsg ([\msgs](../../raw/refs/heads/master/msgs))
  - Creates <ins>SboxMsg.dll</ins> which contains the Sbie user messages in various languages.

* SboxSvc ([\core\svc](../../raw/refs/heads/master/core/svc))
  - Creates the Sbie service.

* Start ([\apps\start](../../raw/refs/heads/master/apps/start))
  - Creates <ins>Start.exe</ins> which is used to start processes in the sandbox.
