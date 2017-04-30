# Payment Gateway

One of the main feature of the **CUK** system is the ability to manage events organized by hosting officers. Officers can create events, modify them, adding images, etc. These created events are then visible to incomings who can join these events and most importantly pay for them using integrated payment gateway.

The Czech IFMSA is using **FIO Bank** as their account holder, therefore payment gateway provided by FIO is used within the system. FIO does not have their own gateway implementation, they are using **EcommMerchant** system. Due to unclear licensing of Ecomm API caller library, `EcommMerchant\Merchant` class is excluded from the source code and has to be provided externally.

If you want to use some different payment gateway, simple replacement of the `Merchant` class will not be enough. There is also `App\Payment\EcommMerchant\EcommTransactionsHelper` which parses responses from Ecomm server and this class has to be rewritten completely according to new communication format. Further modifications might be needed as well.

With regard to the **IFMSA** and their range of activities, it is obvious that they need payment gateway on the multiple places/servers. Easy solution would be to have separate payment gateway implementation on the every such server, or to have one really big system which handles everything. Either of this is feasible, the first one is illogical concerning finances, the second one is just rubbish.

Therefore it was decided that the CUK system should be able to handle **external payments**. This means the CUK system is integrating payment gateway from FIO, but also expose interface which can be used within some external service/webpage the same way CUK uses Ecomm payment gateway. Description of how to use CUK payment gateway follows below.

## Implementation

Implementation of payment method is located in `App\Payment` namespace and access points to this are defined in `EventsPaymentPresenter`. Mentioned presenter is used within CUK system to internal event payments and also to external payments where JSON answers are engaged. Detail description of the particular protocol is below in the next chapter.

* `App\Payment` - payment embracing namespace
	* `EventsTransactionsHelper` - 
	* `ExternalTransactionsHelper` - 
	* `PaymentParams` - general payment parameters loaded from configuration
* `App\Payment\EcommMerchant` - defines functionality concerning Ecomm payment system
	* `EcommParams` - parameters which are used in Ecomm classes and helpers
	* `EcommTransactionsHelper` - 
	* `Merchant` - **not included** - remote Ecomm server API caller
	* `FakeMerchant` - imitates interface of the `Merchant` class, but without calls to remote server
* `App\Payment\External` - defines functionality concerning external services
	* `ExternalService` - represents one external service loaded from configuration
	* `ExternalServices` - holder of all external services which are parsed and loaded from configuration
* `EventsPaymentPresenter` - Defines access points and API for accessing payment feature. Further description follows below.

### EventsPaymentPresenter

@todo

## Integration within External Service

@todo: steps which needs to be done

@todo: service has to be added to configuration in CUK

### Protocol and Endpoints

@todo: responses encoded in json

#### Start Transaction

**Endpoint:** POST `/events-payment/start-external-transaction`

* *Query params:*
	* **key** - 
* *Post params:*
	* **service** - 
	* **amount** - 
	* **currency** - 
	* **ipAddress** - 
	* **description** - 

**Response:**

* `error` - 
* `url` - 
* `transactionId` - 

**Example Response:**

```
php
```

#### Get Transaction Results

**Endpoint:** POST `/events-payment/get-external-transaction-result`

* *Query params:*
	* **key** - 
* *Post params:*
	* **service** - 
	* **transactionId** - 

**Response:**

* `error` - 
* `transactionId` -
* `result` - 
* `resultCode` - 
* `result3dsecure` - 
* `cardNumber` - 

**Example Response:**

```
php
```

### Real-life Integration Example

The CUK payment gateway was already used within one IFMSA project - **PRET & TNT Prague 2017**. PRET&TNT is training event which might be attended by participants from abroad, therefore at least simple registration was needed. During development of PRET&TNT webpages it was decided that integration of payment gateway would be nice feature which will simplify finances management for both involved parties (IFMSA CZ and participants). And that is why the CUK system was rewritten to be also payment gateway provider.

Integration in [PRET&TNT webpages](https://github.com/Neloop/ifmsa-cz-pret-tnt-web) is quite easy and straightforward. Description of important classes follows:

* [PaymentParams](https://github.com/Neloop/ifmsa-cz-pret-tnt-web/tree/master/app/helpers/payment/PaymentParams.php) - ff
* [PaymentConnection](https://github.com/Neloop/ifmsa-cz-pret-tnt-web/tree/master/app/helpers/payment/PaymentConnection.php) - ff
* [PaymentTransactionsHelper](https://github.com/Neloop/ifmsa-cz-pret-tnt-web/tree/master/app/helpers/payment/PaymentTransactionsHelper.php) - ff
* [PaymentPresenter](https://github.com/Neloop/ifmsa-cz-pret-tnt-web/blob/master/app/presenters/PaymentPresenter.php) - ff
