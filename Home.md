# Babel Licensing Docker Demo

The Babel Licensing Docker Demo is a set of files designed to showcase the capabilities of Babel Licensing Service when integrated with a WordPress site. This demo demonstrates how licenses can be managed through the Babel Licensing Web Interface in conjunction with a WordPress frontend for end customers. This guide provides detailed instructions on how to set up and use the Babel Licensing Docker Demo.

![Babel-Licensing-Web](https://github.com/user-attachments/assets/b8868388-436d-4e2a-8a3c-ba542cd84879)

# Demo Contents

The Babel Licensing Docker Demo is available on GitHub and provides everything needed to set up and explore a pre-configured Docker environment. This setup includes a WordPress website integrated with the Babel Licensing Server, allowing you to see how the two work seamlessly together.

**Accessing the Demo Files**

You can clone the GitHub repository containing the demo files using the following command:

```
git clone https://github.com/babelfornet/babel-licensing-docker-demo.git
```

### What’s Included in the GitHub Repository

The GitHub repository contains the necessary Docker and configuration files to set up the demo environment, including:

* Docker Compose and Dockerfiles for setting up containers for WordPress and the Babel Licensing Server.

* Sample configuration files for initializing the demo environment.

### Application Files (Required to Run the Demo)

While the Docker and configuration files are freely available on GitHub, the **Application Files** required to run the demo (e.g., Babel Licensing Server and WordPress plugin) must be obtained separately. These files can be accessed by either: purchasing one of the available [Babel Licensing](https://www.babelfor.net/shop/#babel-licensing) editions, or by requesting a demo through sales@babelfor.net.

## Application Files

The application files are essential components for running and integrating the Babel Licensing Service with your applications or WordPress environment. Below is a detailed list of the files and their purposes:

* _babel_service_net80_11.0.0.0.zip_ Contains Babel Licensing Service version 11 for .NET 8.

* _babel-licensing.zip_ The Babel Licensing WordPress Plugin.

* (Optional) _Babel.Licensing.11.0.0.nupkg_ The NuGet package for the Babel Licensing client library, intended for reference in the test client application.

These files are available upon request by contacting sales@babelfor.net.

## Docker Files

* _compose.yaml_ Docker Compose configuration file.

* _AspNet.dockerfile_ Dockerfile for Babel Licensing Service.

* _WordPress.dockerfile_ Dockerfile for WordPress.

## Babel Licensing Service Configuration Files

These files are essential for setting up and configuring the Babel Licensing Service:

* _licenses.sql_ Initializes the Babel Licensing database.

* _appsettings.json_ Service configuration settings.

* _HttpKeys.cer_, _HttpKeys.pfx_ Certificate files for the HTTPS endpoint.

## WordPress Configuration Files
These files are used to setup and configure WordPress:

* _wordpress.sql_ Script to initialize the WordPress database.

* _wp-config.php_ WordPress configuration file.

* _docker-uploads.ini_ Configuration for WordPress uploads.

* _uploads.zip_ Contains WordPress library files.

We will refer to the folder containing the above files as _babel-licensing-docker-demo_ (**Docker Demo**) folder.

# Prerequisites

To use this demo, ensure you have the following prerequisites, which are included with the purchase of a [Babel Licensing](https://www.babelfor.net/shop/#babel-licensing) edition.

> **NOTE:** If you have not purchased a Babel Licensing edition, you can request the application files by contacting **sales@babelfor.net**.

* A machine running *Windows* or *macOS*.

* The latest version of *Docker* installed.

* Application Files
    - babel_service_net80_11.0.0.0.zip
    - babel-licensing.zip
* License File (_babel.licenses_) or License Key (e.g. JXYIK-WIMAR-8HTOW-5ULM7)

# Start Docker Container

Follow these steps to set up and run the demo.

1. **Copy Application Files**

Copy application files included license file _babel.licenses_ into **Docker Demo** folder. If you received the license key, configure it in the _appsettings.json_ file as shown below:

```
  "Application": {
    ...
    "LicenseKey": "JXYIK-WIMAR-8HTOW-5ULM7",
    ...
```

2. **Run Docker Compose**

Open a command line shell (or PowerShell) and navigate to the folder Docker Demo

Run the following command:
```
docker compose up -d
```
You should have now Docker Container up and running.

![image](https://github.com/user-attachments/assets/5cd637d0-b198-420a-8329-83034ad0f739)

# Accessing WordPress and Babel Licensing Service

Once the Docker containers are running, you can access the following web interfaces on your local machine. These interfaces allow you to explore the integration between WordPress and the Babel Licensing Service.

1. **WordPress Website**

Access the front-facing WordPress site to see how it interacts with the Babel Licensing Service.

URL: http://localhost:8000

This is the main public-facing site where you can view and interact with the WordPress content.

2. **WordPress Admin Interface**

The WordPress Admin Interface allows you to manage the site, including plugins, themes, and content settings.

URL: http://localhost:8000/wp-admin

#### Credentials

- Username: admin
- Password: admin

Use these credentials to log in and configure the WordPress site, such as creating products to use with Babel Licensing or managing other site settings.

3. **Babel Licensing Service Web Interface**

This interface is the administrative hub for managing licenses through the Babel Licensing Service.

URL: https://localhost:5455/

#### Credentials

- Username: admin
- Password: admin

Here, you can manage license keys, configure settings, and explore the full capabilities of the Babel Licensing Service.

4. **Babel Licensing Web API Interface**

The Babel Licensing Web API interface is a developer-oriented tool for testing and interacting with the licensing API using Swagger.

URL: https://localhost:5455/swagger/
API Key: api_u3o7i1au2wycki8awj1kdmp8

Use this interface to view available API endpoints, test API calls, and understand how to integrate the Babel Licensing Service into other applications or workflows.

# Configuring Email Server in WordPress

The Babel Licensing WordPress plugin can send email notifications to end customers to deliver license files and keys when a purchase is made in the WordPress shop. To enable this functionality, WordPress must be configured to access an email server. Here’s how to set up the email configuration in this Docker Demo.

1. **Locate the Configuration File**

Open the wp-config.php file, which is found in the root directory of this Docker Demo installation.

2. **Edit SMTP Configuration**

Edit the following lines to the _wp-config.php_ file. Replace the placeholder values with your actual email server details.

```
define('SMTP_HOST', 'smtp.example.com');          // Replace with your SMTP server address
define('SMTP_PORT', 587);                         // SMTP port (e.g., 587 for TLS, 465 for SSL)
define('SMTP_SECURE', 'tls');                     // Security type ('tls' or 'ssl')
define('SMTP_AUTH', true);                        // Enable SMTP authentication
define('SMTP_USER', 'your-email@example.com');    // SMTP username (your email address)
define('SMTP_PASSWORD', 'your-email-password');   // SMTP password
define('SMTP_FROM', 'no-reply@example.com');      // Email address to show in the "From" field
define('SMTP_FROM_NAME', 'Your Store Name');      // Name to display in the "From" field
```

After saving the configuration ensure the email server credentials are correct by sending a test email from the Licenses, Email menu item:

1. Navigate to Licenses > Emails in the WordPress admin dashboard.
2. Locate the New License email template and click the pencil icon to edit it.
3. On the email edit page:
	* Enter your email address in one of the fields, such as CC or BCC.
	* Click the **Test Send** button to send a test email.

If the email server is configured correctly, you should receive the New License email in your inbox.

> **NOTE:** If you want to use a different email provider for sending emails, consider using a WordPress email plugin like . This plugin allows you to configure and send emails via third-party providers such as Gmail, Outlook, Amazon SES, or other SMTP servers.

# Configuring Geolocation Service

The geolocation service in Babel Licensing allows you to determine the geographical location of clients interacting with the Babel Licensing Service during license requests or validations. This feature is invaluable for enforcing regional access control, improving logging capabilities, and conducting analytics based on user locations.

The **IpApi.is** service provides fast and reliable geolocation by mapping IP addresses to their corresponding geographic data. For more details about this service, visit [IpApi.is](https://ipapi.is).

### Steps to Configure the IpApi.is Service in Babel Licensing

To integrate and configure IpApi.is with the Babel Licensing Service, follow these steps:

1. Enable the Geolocation Service:
	•	In the application configuration, set the _GeolocationService_ property to IpApiIs. This informs Babel Licensing to utilize the IpApi.is service for geolocation.
2. Configure the Service in _appsettings.json_:
	•	Add an IpApiIs section to your application’s _appsettings.json_ file. This section will include the API key required to access the IpApi.is service.

Below is an example configuration snippet:

```
"Application": {
  ...
  "GeolocationService": "IpApiIs"
},
"IpApiIs": {
  "Key": "IPAPI.IS WEB API SERVICE LICENSE KEY"
}
```

# WordPress Admin Interface

The WordPress Admin Interface provides a central hub for managing all aspects of your WordPress site, including plugins, themes, content, and settings. 
To access the WordPress Admin Interface, enter the following URL in your browser:

http://localhost:8000/wp-admin

Use the following admin credentials to log in: 

* Username: admin 
* Password: admin

With the **Babel Licensing** and **WooCommerce** plugins already installed and activated, this interface includes additional features tailored for license and product management.

### WooCommerce 
Manage products, orders, payments, and store settings for your WordPress e-commerce site.

### Licensing (Babel Licensing Plugin)
A dedicated menu for managing software licenses, products, customers, and more. The menu includes the following options:

- Licenses: View and manage active licenses.
- Products: Define and manage licensed products.
- Customers: Manage customer details and assign licenses.
- Templates: Customize license templates used for creating licenses.
- Emails: Define email for license delivery.
- Log: Track licensing-related activities and events.
- Settings: Adjust global configurations for the Babel Licensing plugin.

#### Dashboard Widgets

The main dashboard area provides a quick overview of site activity, including recent posts, comments, drafts, and updates. With the **Babel Licensing** plugin installed, an additional widget titled **Babel Licensing** is displayed.
For more information about **Babel Licensing** WordPress plugin please refer to the online documentation at:

https://babelnet.gitbook.io/babel-licensing/wordpress-plugin

## Licensed Product

The “Licensed Product” is an example product already configured within this demo. The "Licensed Product" is defined in WordPress WooCommerce interface and linked to a corresponding product in the Babel Licensing. This integration ensures seamless communication between the WordPress e-commerce system and the Babel Licensing Service.

You can access the "Licensed Product" by clicking on the "Products" menu item within the WordPress navigation menu.
The corresponding Babel Licensing Product is accessible from the "Products" page, which is located under the "Licenses" section in the WordPress navigation menu.

The link between the WordPress product and the Babel Licensing product is established using the Babel Licensing tab in the WordPress product configuration. 

![image](https://github.com/user-attachments/assets/adbcd74c-3273-4fbc-82a6-7dba0adb675c)

This connection allows WordPress to send specific product information to the Babel Licensing Service whenever a new order is processed. 
As a result:

1. **License Creation**: Upon completing an order, a license is automatically generated in the Babel Licensing system.

2. **License Delivery**: The license is sent directly to the end customer, ensuring efficient and automated license management.

> **NOTE:** The price for Licensed Product is set to 0 to not having to configure the payment merchant in WordPress. You can configure any Payment merchant like _PayPal_ or _Stripe_ to handle the payments made in WordPress.

For more information on creating a Babel Licensing Product that can be linked with WooCommerce, please refer to the online documentation available at:

https://babelnet.gitbook.io/babel-licensing/wordpress-plugin/products

This setup demonstrates the powerful integration between WordPress, WooCommerce, and Babel Licensing, simplifying the management of licensed products for administrators while enhancing the customer experience.

# Licensed Product Purchase Process

Purchasing a **Licensed Product** from your WordPress shop is quick and easy. Customers can complete their order and receive the associated license key by following a simple process designed for convenience and efficiency.

Follow these steps to complete the purchase process.

1. **Access the WordPress Shop**
Navigate to the WordPress homepage at 
If you are logged in as an admin, log out to access the site as a guest user.

2. **Browse the Shop**
From the main menu, click on the Shop link.

3. **Add Product to Cart**
Locate the Licensed Product and click the Add to Cart button.

4. **View the Cart**
Click on the cart icon in the main menu to open the cart sidebar.
From there, click the Go to Checkout button to proceed.

5. **Provide Contact Information**
Under the Contact Information section, enter your email address.
This email address will be used to register the license.
Optionally, check the box to create an account with Babel Licensing if desired.

6. **Fill in Billing Details**
Complete the required fields in the Billing Address section, including name, address, city, state, and ZIP code.

7. **Place the Order**
Click the Place Order button to finalize the purchase.
If your email is not already registered, the system will create a new account for you automatically.

If the email settings in WordPress are configured correctly, you should receive two emails from the WordPress website after completing your purchase. The first email will confirm your order, while the second will include your license details, such as the license key generated during the purchase process.

<img width="1113" alt="myaccount-licenses" src="https://github.com/user-attachments/assets/f4af56b7-e616-4831-9b76-9e142bcde419" />

If you don’t receive these emails, you can easily access your license information from the My Account page. Simply click the user icon in the website’s main menu, then select Licenses from the left navigation bar to view the license associated with your order.

# Testing License Activation Client

The license key generated for an order and sent to the customer via email is used to activate the software. This section provides a step-by-step guide to testing license activation with a sample application. The license activation client showcases how to seamlessly integrate and validate license keys using the Babel Licensing system.

**Step 1: Download the License Activation Sample Application**

Download the license activation sample application from GitHub by running the following command in your terminal or command prompt:

```
git clone https://github.com/babelfornet/license-activation-console-example.git
```

**Step 2: Open the Project in Your IDE**

Navigate to the folder where you downloaded the sample project.
Locate the __ClientActivation.sln__ solution file and double-click it to open the project in your preferred Integrated Development Environment (IDE), such as Visual Studio.

**Step 3: Verify the Babel Licensing Client Library**

Ensure that the Babel Licensing client library is properly referenced in the project. For detailed guidance on setting up the local repository, refer to the Babel Licensing [Client Component](https://babelnet.gitbook.io/babel-licensing/getting-started/client-components) documentation.

**Step 4: Build the Solution**

Once the project is open, build the solution to ensure all dependencies are correctly resolved.
In Visual Studio, you can do this by selecting Build > Build Solution or Build > Rebuild Solution from the menu.
Confirm that the build completes successfully without errors.

**Step 5: Run the Application**

Launch the application in debug mode:
Click on the Start Debugging button in your IDE.
Alternatively, use the IDE-specific shortcut (e.g., press F5 in Visual Studio).

**Step 6: Test License Activation**

Enter the user key received via email when prompted by the application. 
For example:

```
TBINS-ISWRE-EBYXS-DFO4F
```

The application will interact with the Babel Licensing system and validate the license key.

```
Please enter your activation license key:
TBINS-ISWRE-EBYXS-DFO4F
License activated.
License licF82B60D4 valid.
Do you want to deactivate the license? (y/n)
```
 
By following these steps, you can ensure that the license activation process is functioning as expected and properly integrated with the Babel Licensing system.

<img width="1157" alt="myaccount-activation" src="https://github.com/user-attachments/assets/aad49ba9-2895-4eb6-b25c-eff0697c5783" />

Once the license is activated, the software is fully licensed, and future uses will no longer require the activation process. The software will automatically validate the existing license, allowing license information to be retrieved and utilized on the client-side as needed.

#### Viewing Activated Clients

By refreshing the **My Account** page on your WordPress site, the **Licenses** section will display the list of activated clients under the **Activations** table. 
This table provides details such as:

* **Client**: The device or machine where the license was activated.
* **Date**: The date of activation.
* **Actions**: Options to manage the activation (e.g., deactivate).

#### Deactivating a License

If the user no longer requires the license on a specific client (e.g., a machine is being replaced or the license needs to be transferred), they can deactivate the license directly from the Activations table:

1. Locate the client entry in the **Activations** table.
2. Click the **Deactivate** button next to the client.

Deactivating the license will free up a slot, allowing the license to be activated on another machine or device. This feature provides flexibility for managing licenses across multiple devices while maintaining control over activations.

### License Activation and Site Usage

Each activated license consumes one instance of the available activations (referred to as “sites”) defined for the license in the Babel Licensing Service. You can monitor the number of activations for each license as follows:

1. Log in to your WordPress account using the credentials of the account that placed the order.
2. Navigate to the **My Account** page.
3. Under the **Licenses** section, locate the **Sites** column.

This column displays the number of current activations (e.g., 1/1) where:
The first number represents the maximum number of allowed activations for that license.
The second number represents the total activations currently in use.

### Deactivating a License

If the client wishes to move the software to a new machine or free up a slot, they can deactivate the license on the existing machine. This process releases the activation slot, allowing the license to be used on a new device. After deactivation, the software can be reactivated on the new machine using the same license key.

This flexibility ensures that the licensing system accommodates clients’ needs while maintaining control over license usage.
