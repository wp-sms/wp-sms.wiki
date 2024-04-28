This guide will help you add a new SMS gateway to the WP SMS plugin. Follow these steps to integrate your desired gateway and use its features.

### Step 1: Create a New Gateway File
The new gateway file should be placed in the includes/gateways directory. Name the file using this format: ‍`class-wpsms-gateway-GATEWAY_NAME.php`, replacing GATEWAY_NAME with the actual name of your gateway (e.g., `class-wpsms-gateway-twilio.php`).

### Step 2: Register the Gateway
Open the `class-wpsms-gateway.php` file and locate the `$gateways` array. Add your gateway's name (GATEWAY_NAME) to this array.

### Step 3: Implement the Gateway Code
In the following section, we'll guide you through the process of writing the code required to implement your new gateway. This includes setting up the gateway configuration, sending SMS messages, and handling any other necessary functionality.

### Example of gateway class
```
<?php

namespace WP_SMS\Gateway;

// Import necessary classes
use Exception;
use WP_Error;
use WP_SMS\Gateway;
use WP_SMS\Helper;

class sample extends Gateway
{
    private $wsdl_link = ""; // The URL of the gateway's API
    public $tariff = "";
    public $unitrial = false;
    public $unit;
    public $flash = "disable";
    public $isflash = false;

    public function __construct()
    {
        parent::__construct();
        $this->has_key         = false; // The gateway does not require an API key (bool)
        $this->bulk_send       = false; // The gateway does not support bulk sending (bool)
        $this->supportMedia    = false; // The gateway does not support sending MMS (multimedia messages) (bool)
        $this->supportIncoming = false; // The gateway does not support receiving incoming SMS messages (bool)
        $this->validateNumber  = ""; // Show valid phone number formats instructions (string)
        $this->help            = true; // Whether to show help instructions for using the gateway (bool)
        $this->documentUrl     = ""; // The URL of the gateway's documentation (string)

        /**
         * The gatewayFields array defines the settings fields that the user needs to fill out
         * to connect to the gateway. Each field has the following properties:
         * 
         * id: The unique identifier for the field
         * name: The display name of the field
         * desc: A description of what the field is for
         * type: The input type of the field (e.g., text, select, checkbox)
         * options: An array of options for select or radio input types
         */
        $this->gatewayFields = [
            'route' => [
                'id'      => 'route',
                'name'    => 'Route',
                'desc'    => 'Please select SMS route.',
                'type'    => 'select',
                'options' => [
                    'route1' => 'Route 1',
                ]
            ],
        ];

    }

    public function SendSMS()
    {
        /**
         * Apply filters to the sender ID before sending the message.
         * The sender ID is the name or number that appears on the recipient's mobile phone.
         */
        $this->from = apply_filters('wp_sms_from', $this->from);

        /**
         * Apply filters to the recipient's mobile number before sending the message.
         * The mobile number is required and must be validated.
         */
        $this->to = apply_filters('wp_sms_to', $this->to);

        **
         * Apply filters to the message content before sending the message.
         * The message content is required and must be validated.
         */
        $this->msg = apply_filters('wp_sms_msg', $this->msg);

        try {
            /**
             * Remove extra prefixes (e.g., 91, +91, 0091) from mobile numbers if needed.
             * This helper function converts the mobile numbers to the format required by the gateway.
             */
            $this->to = Helper::removeNumbersPrefix(['91', '+91', '0091'], $this->to);

            /**
             * Set the arguments and parameters required to send the message
             *
             * To check the description of the parameters,
             * refer to the class-wpsms-gateway.php file.
             *
             */
            $arguments = [];
            $params    = [];
            $response  = $this->request('GET', $this->wsdl_link, $arguments, $params, true);

            /**
             * Check if the message was sent successfully by the gateway.
             * If the gateway reports an error, throw an exception with the error message.
             * 
             * Note: The code below assumes that the gateway returns a `status` property
             * in the response to indicate whether the message was sent successfully or not.
             * You might need to update this code based on the actual response structure
             * provided by the gateway.
             */
            if ($response->status != true) {
                throw new Exception($response->message);
            }

            /**
             * If there are any other errors or conditions to check for,
             * handle them in a similar way as above.
             */

            /**
             * If there are no errors, the response of the gateway is stored in the database.
             *
             * No need to change the above code.
             */
            $this->log($this->from, $this->msg, $this->to, $response);

            do_action('wp_sms_send', $response);

            return $response;

        } catch (Exception $e) {
            $this->log($this->from, $this->msg, $this->to, $e->getMessage(), 'error');

            return new WP_Error('send-sms', $e->getMessage());
        }

    }

    /**
     * Get the user account balance
     *
     * This function checks if it's possible to connect to the gateway
     * by retrieving the user's account balance
     *
     * @return mixed
     */
    public function GetCredit()
    {
        try {
            /**
             * Check if the API key is provided
             */
            if (empty($this->key)) {
                return new WP_Error('account-credit', 'Please enter your API key.');
            }

            /**
             * If the gateway doesn't provide the user balance, skip the rest
             */
            return 'Unable to check balance!';

            /**
             * Set the arguments and parameters to retrieve the user balance
             */
            $arguments = [];
            $params    = [];
            $response  = $this->request('GET', $this->wsdl_link, $arguments, $params, true);

            /**
             * Check if the balance was retrieved successfully
             */
            if (!isset($response->balance)) {
                throw new Exception($response->message);
            }

            /**
             * Return the user's account balance
             *
             * * Note: The code below assumes that the gateway returns a `balance` property
             * in the response to indicate the user's account balance. You might need to
             * update this code based on the actual response structure provided by the gateway.
             */
            return $response->balance;

        } catch (Exception $e) {
            return new WP_Error('account-credit', $e->getMessage());
        }
    }

    /**
     * Other functions can be added here if needed.
     */

}
```

By following this guide, you'll be able to integrate your preferred SMS gateway into the WP SMS plugin, allowing you to take advantage of its features and functionality.

If you're a service provider and want to add your gateway to our plugin, you can review the conditions for adding a gateway on the [Add new SMS Gateway](https://wp-sms-pro.com/gateways/add-new/) page and get in touch with us.