![Dragonpay](https://www.dragonpay.ph/wp-content/themes/wp365_theme/img/logo_dragonpay.png)  
## Welcome to Dragonpay 3.0 wiki!  
  
This library will help you integrate your application with Dragonpay payment gateway.  

### Supported PHP versions:  
* 5.6
* 7.*  

***

### Getting Started  
1. Download library using composer:  
* `composer require crazymeeks/dragonpay v3.0`  
2. After downloading, use the Dragonpay class anywhere in your code:  
* `use Crazymeeks\Foundation\PaymentGateway\Dragonpay;`  

***

### Example  
```php
<?php

namespace YourNameSpace;

class ExampleClass
{

     public function postCheckout()
     {
          $parameters = [

            'merchantid' => 'MERCHANTID', # Varchar(20) A unique code assigned to Merchant
            'txnid' => 'TXNID', # Varchar(40) A unique id identifying this specific transaction from the merchant site
            'amount' => 1, # Numeric(12,2) The amount to get from the end-user (XXXX.XX)
            'ccy' => 'PHP', # Char(3) The currency of the amount
            'description' => 'Test', # Varchar(128) A brief description of what the payment is for
            'email' => 'test@example.com', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        $dragonpay->setParameters($parameters)->away();

     }
}
```