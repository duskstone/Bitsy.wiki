# Frontend Routes 
**Our components are organized as follows:**  

* `Root`   
    * `App`    
         * `NavBar`    
              * _SearchBar_
              * _SignIn_
              * _Cart_
              * _CatergoryTabs_
         * `MainComponent`
         * `Footer`
              * _HelpTabs_     
           
**The following routes, defined in `App`, will render components between `NavBar` and `Footer`.**     

* `/`     
    * `Splash`    
* `/login`     
    * `SessionForm`    
* `/signup`     
    * `SessionForm`
* `/users/:userId`
    * ProfileComponent
* `/products`
    *ProdcutsIndex
* `/products/:productId`
    * ProductComponent 
* `/cart/new`
    * CartForm
* `/cart/cartId`
    * CartShow
* `/cart/cartId/edit`
    * CartForm
* `/reviews/new`
    * ReviewForm
* `/reviews`
    * ReviewIndex
* `/reviews/:reviewId`    
    * ReviewShow
* `/reviews/:reviewId/edit`     
    * ReviewForm
* `/shops/new`
    * ShopForm
* `/shops/:shopId`    
    * ShopShow
* `/shop/:shopId/edit`     
    * ShopForm



 