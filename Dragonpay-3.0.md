![Dragonpay](https://www.dragonpay.ph/wp-content/themes/wp365_theme/img/logo_dragonpay.png)  
## Welcome to Dragonpay 3.0 wiki!  
  
This library will help you integrate your application with Dragonpay payment gateway.  

# Changed log  
`Crazymeeks\Foundation\PaymentGateway\Dragonpay\Dragonpay` is now `Crazymeeks\Foundation\PaymentGateway\Dragonpay`

### Supported PHP versions:  
* 5.6
* 7.x  

***
### What's new?  
* Parameters are now consistent in both SOAP/XML Web Service Model and a normal request.
* Added Exceptions for easy debugging.
* Since Credit Card is not supported in sandbox, you can mock `Crazymeeks\Foundation\PaymentGateway\Dragonpay` and stub `useCreditCard()` method during your testing.
* Throws Exceptions whenever error occured during PS communication for easy debugging.
* Payment channel settings
* Pre-selecting Payment Channel

### In this page
* `Getting Started`
* `SOAP/XML Web Service Model`
* `Using Credit Card`
* `Filtering Payment Channels`
* `Pre-selecting Payment Channel`
* `Payment Mode`
* `Exceptions`
* `Postback & Return URL`
* `Tips`

***

### Getting Started  
1. Download library version **v3.0.0** or **v3.1.0** using composer:  
 `composer require crazymeeks/dragonpay v3.0.0`  
2. After downloading, use the` Dragonpay` class anywhere in your code:  
 `use Crazymeeks\Foundation\PaymentGateway\Dragonpay;`  

***

### Example  
```php
<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;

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
            'email' => 'some@merchant.ph', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        // Set parameters, then redirect to dragonpay
        $dragonpay->setParameters($parameters)->away();

     }
}
```  

***
### SOAP/XML Web Service Model(Recommended)   
For **GREATER SECURITY**, you can use the API using XML Web Service Model. Under this model, the parameters are not passed through browser redirect which are visible to end-users. Instead parameters are exchanged directly between the Merchant site and Payment Switch servers through SOAP calls. The PS will return a token which you will be used to redirect to PS.  
Just make sure you have `SoapClient` enabled/installed on your system and call `getToken()` method.  
 You can do it by:  
```php
<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;
use Crazymeeks\Foundation\PaymentGateway\Dragonpay\Token;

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
            'email' => 'some@merchant.ph', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        // Get token from Dragonpay
        $token = $dragonpay->getToken($parameters);
        // If $token instance of Crazymeeks\Foundation\PaymentGateway\Dragonpay\Token, then proceed
        if ( $token instanceof Token ) {
             $dragonpay->away();
        }


     }
}

```  

***
### Using Credit Card  
To use credit card payment, please make sure you have SoapClient installed/enabled on your system and make call to `useCreditCard($parameters)` method. This method will throw `Crazymeeks\Foundation\Exceptions\SendBillingInfoException` when error occurred.  

**Note:** credit card is only available in production.  
```php
<?php

<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;
use Crazymeeks\Foundation\PaymentGateway\Dragonpay\Token;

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
              'email' => 'some@merchant.ph', # Varchar(40) email address of customer
              'password' => 'MERCHANTKEY', # This will be use to generate a digest key
              'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
              'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

              'firstName' => 'John',
              'lastName'  => 'Doe',
              'address1'  => '#123 Chocolate Hills',
              'address2'  => 'Sweet Mountain',
              'city'      => 'Hillside',
              'state'     => 'Bohol',
              'country'   => 'PH',
              'zipCode'   => '1201',
              'telNo'     => '63 2029',
        ];

        // Initialize Dragonpay
        $testing = false; # Set Payment mode to production
        $dragonpay = new Dragonpay( $testing );
        $dragonpay->useCreditCard($parameters)->away();
        
        # If you want to use SOAP, just chain call
        # getToken($parameters) method like below
        # $dragonpay->useCreditCard($parameters)->getToken($parameters)->away();

     }
}

```  

***
### Filtering Payment Channels  
##### Available payment channels:  
* `Dragonpay::ONLINE_BANK`
* `Dragonpay::OTC_BANK`
* `Dragonpay::OTC_NON_BANK`
* `Dragonpay::PAYPAL`
* `Dragonpay::GCASH`
* `Dragonpay::INTL_OTC`  
  
Payment Channels are grouped together by type. E.g `Online Banking`, `Over-the-Counter/ATM`, etc.
You can set payment channel by calling `filterPaymentChannel()` method and pass one of the available payment channels above.  
```php

<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;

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
            'email' => 'some@merchant.ph', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        // Filter payment channel
        $dragonpay->filterPaymentChannel( Dragonpay::ONLINE_BANK );
        // Set parameters, then redirect to dragonpay
        $dragonpay->setParameters($parameters)->away();

     }
}
```  

***
### Pre-selecting Payment Channels
If you want to go directly to a payment channel without having to select from the dropdown list and without stopping by the Dragonpay selection page, you can chain call the `withProcid($procid)` method. This method will throw `Crazymeeks\Foundation\Exceptions\InvalidProcessIdException` when processor id is not supported.  
**Note:** This feature is currently supported only for the following processor id's:  
* Globe Gcash
* Credit Cards
* PayPal  
  
**Available Processors:**  
* `Processor::CREDIT_CARD`
* `Processor::GCASH`
* `Processor::PAYPAL`  
Usage: Import `Crazymeeks\Foundation\PaymentGateway\Options\Processor` class
```php
<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;
use Crazymeeks\Foundation\PaymentGateway\Options\Processor;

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
            'email' => 'some@merchant.ph', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        // Set parameters, then redirect to dragonpay
        $dragonpay->setParameters($parameters)
                  ->withProcid(Processor::CREDIT_CARD)
                  ->away();

        ## Or if you prefer using SOAP/XML web service
        #$token = $dragonpay->getToken($parameters);
        #if ( $token instanceof Crazymeeks\Foundation\PaymentGateway\Dragonpay\Token ) {
              // use procid
        #      $dragonpay->withProcid(Processor::CREDIT_CARD)->away();
        #}
        

     }
}

```
#### Note: Additional Processors has been integrated and will be available in the next release. But if need it, just install `dev-master` version.
**New Processors are:**  
* `Processor::BAYADCENTER`
* `Processor::BITCOIN`
* `Processor::CEBUANA_LHUILLIER`
* `Processor::CHINA_UNIONPAY`
* `Processor::DRAGONPAY_PREPARED_CREDITS`
* `Processor::ECPAY`
* `Processor::LBC`
* `Processor::MLHUILLIER`
* `Processor::ROBINSONS_DEPT_STORE`
* `Processor::SM_PAYMENT_COUNTERS`
***
### Payment Mode
  
By default, the payment mode of this library is sandbox. To change this to production, just pass boolean `false` to constructor of `Crazymeeks\Foundation\PaymentGateway\Dragonpay`.  
```php
<?php

$testing = false;
$dragonpay = new Dragonpay($testing);
```
***
### Exceptions
  
You can wrap your code in a `try{}catch(){}` and use `Crazymeeks\Foundation\Exceptions\PaymentException` so you can catch error and see error message safely when something went wrong.  
```php
<?php

namespace YourNameSpace;

use Crazymeeks\Foundation\PaymentGateway\Dragonpay;
use Crazymeeks\Foundation\Exceptions\PaymentException;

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
            'email' => 'some@merchant.ph', # Varchar(40) email address of customer
            'password' => 'MERCHANTKEY', # This will be use to generate a digest key
            'param1' => 'param1', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed
            'param2' => 'param2', # Varchar(80) [OPTIONAL] value that will be posted back to the merchant url when completed

        ];

        // Initialize Dragonpay
        $dragonpay = new Dragonpay();
        // Set parameters, then redirect to dragonpay
        try {
              $dragonpay->setParameters($parameters)->away();
        } catch(PaymentException $e){
             echo $e->getMessage();exit;
        } catch(\Exception $e){
             echo $e->getMessage();
        }

     }
}
```

***
### Postback & Return URL
Handling Postback will be included in the next official release. But you need it, install `dev-master`.  
Then you can call the `handlePostback()` method. This accepts Closure or Object that implements `Crazymeeks\Foundation\PaymentGateway\Handler\PostbackHandlerInterface`. `handlePostback()` method will pass an array like this:  
```php

array(
   'txnid' => '109019',
   'refno' => '0398739',
   'status' => 'S',
   'message' => 'loioeiu8398!)()39483',
   'digest'  => '0oi30430aoi!)04490',
   'description' => 'Success'
)

```
  
Using closure/anonymous function:    
```php
<?php
$dragonpay = new Dragonpay();
$dragonpay->handlePostback(function($data){
     // do your stuff here like save data to your database.
     $insert = "Insert INTO mytable(`txnid`, `refno`, `status`) VALUES ($data['txnid'], $data['refno'])";
     mysql_query($insert);

     # or if you are in Laravel, you can use Model of DB Facade...
     // DB::table('mytable')->insert($data);
     
});
```  
  
Or you can create your own class that implements `Crazymeeks\Foundation\PaymentGateway\Handler\PostbackHandlerInterface`:   
```php
<?php
class MyPostBackHandler implements PostbackHandlerInterface
{
      public function handle(array $data)
      {
          // do your stuff here like save data to your database.
           $insert = "Insert INTO mytable(`txnid`, `refno`, `status`) VALUES ($data['txnid'], $data['refno'])";
           mysql_query($insert);

           # or if you are in Laravel, you can use Model of DB Facade...
           // DB::table('mytable')->insert($data);
      }
}
$dragonpay = new Dragonpay();
$dragonpay->handlePostback(new MyPostBackHandler());
```  
Returns:  
   The return of the callback

***

### Tips
Do not use email domain `@example.com`. It seems the Payment switch does not accept it.  
  
### Miscellaneous
If you found any security issues or bugs, it will be a big help if you raise an issue or email the author directly and will address it right away.  
I encourage you to contribute in this package. Just create pull request. `#sharingiscaring`