## Shiprocket integration in MyGlamour

### Step 1:

**Creating a "proxy.php" file to get the end point for all the required service from the shiprocket service with the help of API:-**
```
$shiprocketBaseUrl = 'https://apiv2.shiprocket.in/v1/external/';
$loginEndpoint = $shiprocketBaseUrl . 'auth/login';
$orderEndpoint = $shiprocketBaseUrl . 'orders/create/adhoc';
$AWBAssignmentEndpoint = $shiprocketBaseUrl . 'courier/assign/awb';
$PickUPRequestEndpoint = $shiprocketBaseUrl . 'courier/generate/pickup';
$shipmentTrackingEndpoint = $shiprocketBaseUrl . 'courier/track/shipment/'; // Fix the typo here
$shipmentcancelEndpoint = $shiprocketBaseUrl . 'orders/cancel'; 
$AddPickupAddressEndpoint = $shiprocketBaseUrl . 'settings/company/addpickup'; 

```
**Endpoint are access on the basis of action provided by the admin with the help of switch statement**


```
switch ($requestData->action) {
    case 'login':
        $endpoint = $loginEndpoint;
        break;
    case 'createOrder':
        $endpoint = $orderEndpoint;
        break;
    case 'assignAWB':
        $endpoint = $AWBAssignmentEndpoint;
        break;
    case 'generatePickup':
        $endpoint = $PickUPRequestEndpoint;
        break;
    case 'trackShipment':
        $endpoint = $shipmentTrackingEndpoint . $requestData->shipmentId;
        break;
    case 'cancelorder':
        $endpoint = $shipmentcancelEndpoint;
        break;
    case 'addPickupAddress':
        $endpoint = $AddPickupAddressEndpoint;
        break;
    // Add more cases as needed for other actions

    default:
        // Handle unsupported actions or set a default endpoint
        break;
}
```
## Step 2:

**Creating a file "proxy 1" in order to fetch the required detail of the specific product from the URL**

```
$action = $_GET['action'] ?? '';
$token = $_GET['token'] ?? '';
$shipmentId = $_GET['shipmentId'] ?? '';
```
The above file is extracting the data of a product from the url in which the generated token , shipment_id is mentioned which further helping in generating the track of that particular product .

## Step 3:

**Creating a file named as "webhook_url.php"** 

The above file is helping the admin to update the status of the ordered product to the shiprocket by below ways 

1. Checking  the authentication of admin with the help of provided email and password which indirectly helping in Login the admin with the shiprocket 
service ->

```
  const loginResponse = await fetch(proxyEndpoint, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify({
                    action: 'login',
                    data: {
                        email: "{{ config('shiprocket.user_id') }}",
                        password: "{{ config('shiprocket.password') }}",
                    }
                }),
            });
```
2. Admin is updating the status of the product through his/her end whether the product is Rejected , Packed or Out for delivery.
```
    switch (currentStatus) {
                case 'PICKED UP':
                    changeDeliveryStatus('intransit');
                    break;
                case 'OUT FOR DELIVERY':
                    changeDeliveryStatus('out_for_delivery');
                    break;
                case 'DELIVERED':
                    changeDeliveryStatus('delivered');
                    break;
                // case 'CANCELED':
                //     changeDeliveryStatus('canceled');
                //     break;
                case 'Return Delivered':
                    changeDeliveryStatus('returned');
                    break;
                case 'Undelivered':
                    changeDeliveryStatus('failed');
                default:
                    // Handle other statuses if needed
                    break;
            }
```

### Step 4 :
**Creating the file "ShipRocket Controller"** <br>
 This file contain the function of login and index which route for which have been defined in "Admin.php" file <br>
**Login**<br>
This function helping the admin to login shiprocket with the help of email and password
```
 public function __construct()
    {
        $config = Helpers::get_business_settings('shiprocket_credentials');
        $this->loginDetails = Shiprocket::login([
            'email' => isset($config) ? $config['email'] : 'no_email@email.com',
            'password' => isset($config) ? $config['password'] : 'no_password'
        ]);

    }
```
**Index** <br>
The index function defined in shiprocket Controller is redirecting the admin to the login page with the help of a valid status code <br>
```
  public function index()
    {
        if ($this->loginDetails['status_code'] != 200) {
            return view('admin-views.shiprocket.login');
            dd($this->loginDetails['message']);
        }

        $orderDetails = [
            'per_page' => 20,
        ];
        $response = Shiprocket::order($this->loginDetails['token'])->getOrders($orderDetails);
    }
```

**The view page for updating credential with shiprocket Api by admin is written views>admin-views>business-setting>ship-rocket-config>view.blade.php**










