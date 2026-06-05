<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/shorodokvlad/WOL">
    <img src="assets/wakeonlan_logo.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">WakeOnLan (WOL) GSM Controller</h3>

  <p align="center">
    A robust Windows Forms utility to trigger Wake-on-LAN Magic Packets via GSM SMS and Call notifications.
    <br />
  </p>
</div>

<!-- ABOUT THE PROJECT -->
## About The Project
![Screenshot](assets/wakeonlan_ui.png)
This is a secure and lightweight Windows Forms desktop application built in C# (.NET Framework 4.7.2). It communicates with any standard serial GSM modem using AT commands to monitor incoming phone calls and text messages. When an authorized phone number triggers the modem, the application automatically constructs and transmits a Wake-on-LAN Magic Packet to wake up the specified computer.

Key features include:
* **Multi-Channel Triggering**: Wake up computers remotely via phone call (zero airtime cost, the system automatically rejects the call) or via SMS text messages containing custom codewords.
* **Granular Access Control List (ACL)**: Restrict triggers to registered, normalized phone numbers configured directly in the app.
* **Flexible Device Configuration**: Map individual user entries to specific MAC addresses, enabling separate configurations for different devices.
* **Live System Monitoring & Log Archiving**: Features an interactive activity log panel that registers serial port activity, unauthorized attempts, and sent packets, with options to export logs to text files.
* **Persistent XML Configuration**: State and user settings are automatically serialized and saved locally to `config.xml`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![C#][CSharp-shield]][CSharp-url]
* [![.NET Framework][DotNet-shield]][DotNet-url]
* [![Windows Forms][WinForms-shield]][WinForms-url]
* [![PlantUML][PlantUML-shield]][PlantUML-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Follow these instructions to get the project set up, configured, and running on your local machine.

### Prerequisites

You need the following installed or available on your machine:
* **Windows OS** (required to run the Windows Forms desktop application)
* **Visual Studio 2022** (with *.NET Desktop Development* workload enabled) or a compatible MSBuild environment
* **GSM Modem** connected via serial/COM interface (USB dongle or serial modem, e.g., SIM800L, Wavecom, Huawei, etc.)
* **SIM Card** with active incoming SMS and call features, unlocked (PIN security disabled)

### Installation

1. **Clone the repository**
   ```sh
   git clone https://github.com/shorodokvlad/WOL.git
   ```
2. **Open the Solution**
   * Open the project directory and open `WakeOnLan.slnx` in Visual Studio 2022.
3. **Connect and Configure the Modem**
   * Plug your GSM modem into an available USB/Serial port on your Windows PC.
   * Open Device Manager to identify the assigned COM port (e.g., `COM3`, `COM4`).
4. **Build and Run**
   * Press `F5` or click **Start** in Visual Studio to build and launch the application.
   * The program will load the default user grid and create a `config.xml` configuration file in the execution directory (under `bin/Debug/` or `bin/Release/`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

Once the application is running:
1. **Configure Serial Port**: Select the correct serial port from the dropdown menu (e.g., `COM3`) and click `Refresh Ports` if your modem was connected recently.
2. **Add Authorized Users**:
   * Click **Add User** (`btnAdd`).
   * Specify the user's name, phone number (e.g., `07XXXXXXXX`), target computer's physical MAC address (e.g., `00:11:22:33:44:55`), and configure trigger options.
   * Enable `Call Trigger` (to wake via phone call) and/or `SMS Trigger` (to wake via text message with a custom codeword like `start`).
3. **Save Configuration**: Click **Save** (`btnSave`) to update settings and save them locally to `config.xml`.
4. **Start Listening**: Click **Start** (`btnStart`) to open the port. The app initializes the modem via standard AT commands (`ATE0`, `AT+CMGF=1`, `AT+CLIP=1`, `AT+CNMI=2,1,0,0,0`).
5. **Wake Your System**:
   * **By Call**: Dial the modem's phone number. The modem will detect the caller, hang up immediately, verify the number in the authorized users list, and broadcast a UDP magic packet on Port 9 if authorized.
   * **By SMS**: Send the expected SMS message (e.g., `start`) to the modem. The application will receive the SMS, process the WOL command, delete the message from the SIM storage to prevent memory overflow, and wake up the target computer.
6. **Analyze logs**: View all activities in real time at the bottom log panel. Click **Save Logs** to save them to `Data/Logs/` directory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- LICENSE -->
## License

Distributed under the MIT License.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Vladislav Shorodok - [@shorodokvlad](https://twitter.com/shorodokvlad) - vlad.shorodoc@gmail.com

Project Link: [https://github.com/shorodokvlad/WOL](https://github.com/shorodokvlad/WOL)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS & IMAGES -->
[CSharp-shield]: https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white
[CSharp-url]: https://learn.microsoft.com/en-us/dotnet/csharp/
[DotNet-shield]: https://img.shields.io/badge/.NET_Framework_4.7.2-512BD4?style=for-the-badge&logo=.net&logoColor=white
[DotNet-url]: https://dotnet.microsoft.com/
[WinForms-shield]: https://img.shields.io/badge/Windows_Forms-0078D6?style=for-the-badge&logo=windows&logoColor=white
[WinForms-url]: https://learn.microsoft.com/en-us/dotnet/desktop/winforms/
[PlantUML-shield]: https://img.shields.io/badge/PlantUML-000000?style=for-the-badge&logo=plantuml&logoColor=white
[PlantUML-url]: https://plantuml.com/
