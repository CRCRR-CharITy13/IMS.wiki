# General Architecture

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/0eeefd3b-1b45-4d68-936c-aab1175ae6dd)

# Item Management System
## Architecture

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/de95a869-9f5c-4f24-8b9a-1b4c65b84f70)

## APIs
### Common information
* Implementation file: IMS/gik-api/routers/items/items.go
* Router management file: IMS/gik-api/routers/router.go
* API group: items/

### Add item

* Type: PUT
* Input: 
    * sku
    * name
    * size
    * price
    * total_stock
* Output
    * Success : 200 OK
    * Unsuccess: error code
* API call example: http://127.0.0.1:3001/items/add

**Example**

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/80b49d18-524b-4952-9fc1-811d73c4d5e6)


## Front-End
* Implementation file: IMS/gik-dashboard/src/inventory/Items.tsx
    * Function: CreateItemModal
    * Function: ItemManager
* Management file: IMS/gik-dashboard/src/Inventory.tsx

**Example**

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/d26022ad-ef88-4a37-8cec-c72d0ef4ff67)

## Manual Testing
**API client**: Insomnia (https://github.com/Kong/insomnia)

**Required**: Authentication

_**Step-1 Prelogin:**_

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/5e7982f6-8742-40a1-9a81-90e00e30b1d3)

_**Step-2 Login:**_

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/5eb3effd-16cd-4fb0-8434-2ebf5d686f83)

Set parameter "remember=true"

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/6988cd44-e9c3-496c-9c36-c50d02a001a9)

### Test "Add Item" API

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/bb69516c-3117-4e63-b624-260fcaa12820)

## Automatics Integration testing

Details: IMS\gik-api\test\routers\items\items_test.go

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/005514dd-0412-4ff4-bd46-2544f180bbfb)

