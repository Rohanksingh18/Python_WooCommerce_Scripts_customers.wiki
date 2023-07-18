Welcome to the Python_WooCommerce_Scripts_customers wiki!


# Delete WooCommerce Users Script Wiki

Welcome to the Delete WooCommerce Users Script Wiki! This wiki serves as a central repository for documentation, project information, and collaboration related to the Delete WooCommerce Users Script.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Usage](#usage)
5. [Customization](#customization)
6. [License](#license)

## Project Overview

The Delete WooCommerce Users Script is a Python script that allows you to delete all users (customers) from your WooCommerce store, excluding the 'Admin' user. It utilizes the WooCommerce API to interact with your store and perform the deletion process. This script provides a convenient way to manage and clean up your WooCommerce user database.

## Prerequisites

Before running the script, ensure that the following prerequisites are met:

- Python 3 is installed on your system.
- You have WooCommerce API credentials (URL, consumer key, and consumer secret) for your WooCommerce store.
- Environment variables are set for the WooCommerce API credentials (`WOO_URL`, `WOO_KEY`, `WOO_SECRET`).

## Installation

To install and set up the Delete WooCommerce Users Script, follow these steps:

1. Clone this repository or download the script file (`delete_users.py`) to your local machine.

2. Install the required dependencies using pip:

   ```
   pip install woocommerce
   ```

## Usage

To use the Delete WooCommerce Users Script, follow these steps:

1. Set the required environment variables for the WooCommerce API credentials:

   ```
   export WOO_URL="https://your-woocommerce-store.com"
   export WOO_KEY="your-consumer-key"
   export WOO_SECRET="your-consumer-secret"
   ```

2. Open a terminal or command prompt and navigate to the directory where the script is located.

3. Run the script:

   ```
   python delete_users.py
   ```

   The script will connect to your WooCommerce store using the provided API credentials, retrieve all customers, and delete all users except the 'Admin' user.

## Customization

The Delete WooCommerce Users Script can be customized based on your specific requirements:

- If your WooCommerce API credentials are not set as environment variables, you can modify the script and assign the credentials directly to the `url`, `consumer_key`, and `consumer_secret` variables in the script file.

- The script uses the `woocommerce` Python package. If you need to customize the WooCommerce API settings (e.g., API version, authentication method), you can refer to the package documentation for more information: [woocommerce Python package](https://pypi.org/project/woocommerce/).

- The script currently assumes that the 'Admin' user has the exact username 'Admin'. If your 'Admin' user has a different username, you can modify the script and update the comparison accordingly.

## License

This script is provided under the terms of the [MIT License](https://opensource.org/licenses/MIT).

Feel free to update and expand the wiki pages to provide comprehensive documentation and project information. Collaboration is encouraged, so please contribute and help improve the wiki for the benefit of all project stakeholders.

Happy documenting and collaborating!
