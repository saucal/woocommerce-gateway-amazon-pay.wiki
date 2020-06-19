A few recommended settings to get you started.

#### WooCommerce Configuration
Setup a shipping zone so that we can test delivery addresses

#### Amazon Pay Plugin Settings
A fresh installation will more or less default to these, but it’s worth checking:

| **Amazon account details** |  |
| ------------- | ------------- |
| Use Login with Amazon App | On (might be hidden and forced on) |
| Subscriptions support | Yes
| **Advanced configurations** |  |
| Login Authorization Mode | Optimal
| Payment Capture | Authorize and Capture the payment when the order is placed
| Authorization processing mode | Optimal (fallback asynchronous attempt after synchronous failure)
| **Display options** |  |
| Cart login button display | Button
| Button type | Button with text Amazon Pay
| Button size | Medium
| Button color | Gold
| Button language | Detect from buyer’s browser
| Standard checkout button | Off
| **Miscellaneous** | |
| Debug | On
| Hide Button Mode | Off

