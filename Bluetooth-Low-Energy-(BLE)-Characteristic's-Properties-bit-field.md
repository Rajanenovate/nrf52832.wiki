![characteristic properties bit field](https://devzone.nordicsemi.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-12-DZ-17/Properties.png)

More [Info](https://devzone.nordicsemi.com/tutorials/b/bluetooth-low-energy/posts/ble-characteristics-a-beginners-tutorial)

#define GATT_PERMIT_READ 	0x01 	//!< Attribute is Readable  
#define GATT_PERMIT_WRITE 	0x02 	//!< Attribute is Writable  
#define GATT_PERMIT_AUTHEN_READ 	0x04 	//!< Read requires Authentication  
#define GATT_PERMIT_AUTHEN_WRITE 	0x08 	//!< Write requires Authentication  
#define GATT_PERMIT_AUTHOR_READ 	0x10 	//!< Read requires Authorization  
#define GATT_PERMIT_AUTHOR_WRITE 	0x20 	//!< Write requires Authorization  
#define GATT_PERMIT_ENCRYPT_READ 	0x40 	//!< Read requires Encryption  
#define GATT_PERMIT_ENCRYPT_WRITE 	0x80 	//!< Write requires Encryption  
More [Info](http://dev.ti.com/tirex/content/simplelink_cc13x0_sdk_1_30_00_06/docs/blestack/html/ble-stack-2.x/index.html)