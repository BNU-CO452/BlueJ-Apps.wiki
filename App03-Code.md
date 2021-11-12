~~~java
    /**
     * Find a product to match the product id,
     * if not found return null
     */
    public Product findProduct(int productID)
    {
        for(Product product : stock)
        {
            if(product.getID() == productID)
                return product;
        }
        
        return null;
    }
    

    private void buyProducts()
    {
        Product product;
        int quantity = 1;
        
        for(int id = 100; id <= 110; id++)
        {
            product = stock.findProduct(id);
            if(product == null)
            {
                System.out.println("Product " + id + " Not found");
            }
            else
            {
               
               quantity = generator.nextInt(20);
               stock.buyProduct(id, quantity);
            }
        }
    }
~~~