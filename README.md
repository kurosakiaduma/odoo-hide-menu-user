# Hide Any Menu User Wise

[![CI](https://github.com/kurosakiaduma/odoo-hide-menu-user/actions/workflows/ci.yml/badge.svg)](https://github.com/kurosakiaduma/odoo-hide-menu-user/actions)

Hide menu items for specific users in Odoo through a simple and intuitive interface.

## Features

- Hide any menu item per user
- Import menu lists via an Excel spreadsheet
- Lightweight and easy to configure

## Compatibility

| Odoo Version | Supported |
|--------------|-----------|
| 14.0         | ✔️        |
| 15.0         | ✔️        |
| 16.0         | ✔️        |
| 17.0         | ✔️        |
| 18.0         | ✔️        |

## Installation

1. Clone or download this module into your Odoo addons directory:
   ```bash
   git clone https://github.com/kurosakiaduma/odoo-hide-menu-user.git
   ```
2. Install Python dependencies:
   ```bash
   pip install openpyxl
   ```
3. Restart Odoo and update the apps list.
4. Install the "Hide Any Menu User Wise" module from Apps.
5. Grant access rights under **Settings → Users → Access Rights**.

## Usage

1. Go to **Settings → Users**, select a user.
2. Click **Import Menu List** to upload an Excel file of menus to hide.
3. Save and enjoy a customized menu view per user.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for details.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This module is licensed under the AGPL-3.0 License. See [LICENSE](LICENSE) for details.
