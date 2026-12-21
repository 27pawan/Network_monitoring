# Network Monitor

![Network Monitor]https://github.com/27pawan


![Follow](https://img.shields.io/github/followers/27pawan.svg?style=social&label=Follow)

![Stars](https://img.shields.io/github/stars/27pawan/Network_monitoring.svg)

![Issues](https://img.shields.io/github/issues/27pawan/Network_monitoring.svg)

![Pull Requests](https://img.shields.io/github/issues-pr/27pawan/Network_monitoring.svg)


## Overview

This Python program serves as a simple yet effective network monitor, providing real-time information about data usage and network speeds. It calculates and displays total upload and download data in megabytes, along with current upload and download speeds, both in megabits per second (Mibps).

## Features

- **Real-time Monitoring:** Continuously monitors network usage and updates statistics at a specified interval.
- **Clear Console Display:** Utilizes the `psutil` and `pyfiglet` libraries to present information in a visually appealing and easy-to-read format.
- **User-Friendly:** Offers a clean interface with custom-styled text and a dynamic heading.
- **Bounded logs:** `data_usage_log.txt` and `data_totals.txt` keep only the most recent 1000 lines, and are excluded from git via `.gitignore`.

## How to Use

1. Ensure you have Python installed on your system.
2. Install required Python libraries using the following command:
   ```bash
   pip install psutil pyfiglet
   ```
3. Run the program by executing the script:
   ```bash
   python network_monitor.py
   ```

## Contributions

Contributions are welcome! Feel free to open issues or submit pull requests.

## License

This project is licensed under the [MIT License](LICENSE.md).

---

![Python3](http://ForTheBadge.com/images/badges/made-with-python.svg) 
