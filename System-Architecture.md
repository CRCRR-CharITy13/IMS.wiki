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
![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/bb69516c-3117-4e63-b624-260fcaa12820)

## Front-End
* Implementation file: IMS/gik-dashboard/src/inventory/Items.tsx
    * Function: CreateItemModal
    * Function: ItemManager
* Management file: IMS/gik-dashboard/src/Inventory.tsx

**Example**
![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/d26022ad-ef88-4a37-8cec-c72d0ef4ff67)

## Testing
