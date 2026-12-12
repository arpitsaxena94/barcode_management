# SHUBH LABH Barcode — Native app upgrade

This upgrade adds two app shells around the existing Spring Boot + MySQL application:

- `desktop-windows/`: Windows WinForms + Microsoft Edge WebView2 shell. It starts the backend JAR and shows the dashboard in its own desktop window, not a Chrome tab.
- `android-capacitor/`: Android Capacitor shell. User enters the PC's Wi-Fi IPv4 address; the shell loads the existing app served by the PC. Both devices use the same MySQL database on the PC.

## Important architecture
The PC is the server. MySQL and Spring Boot must be running on the PC for the phone to work. This is offline from the internet, but still requires the same local Wi-Fi/hotspot. If the PC is off, the phone cannot access the shared database. Camera scanning is not included.

## Windows build
1. In project root, set the correct MySQL password in `src/main/resources/application.properties`.
2. Run `mvn clean package`.
3. Copy `target\barcode-management-1.0.0.jar` to `desktop-windows\backend\` (create folders if needed).
4. Install .NET 8 SDK and ensure Microsoft Edge WebView2 Runtime is present.
5. Run:
   ```powershell
   cd desktop-windows
   dotnet publish -c Release -r win-x64 --self-contained true -o release
   ```
6. The JAR is copied into the release output by the project file. Launch `release\SHUBH LABH Barcode.exe`.

The desktop shell is an EXE plus its published runtime/dependency files and backend JAR, not a single-file portable binary. MySQL remains separately installed as a Windows service.

## Android build
See `android-capacitor/README.md`. Build on Windows with Node.js + Android Studio/SDK. First-time dependency/SDK downloads may require internet; the installed app's normal LAN operation does not.

## Network
- Spring Boot: `server.address=0.0.0.0`, `server.port=8080`.
- Windows Firewall: allow inbound TCP 8080 on Private profile only.
- Phone and PC must be on same Wi-Fi/hotspot.
- On Android, enter the PC's current IPv4 address. DHCP can change it; reserve a DHCP address in router settings if desired.
- Do not port-forward 8080 to the internet.
